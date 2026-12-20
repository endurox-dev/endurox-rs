Rust bindings for Enduro/X.

# Enduro/X v9 APIs

The binding requires matching Enduro/X v9 headers and libraries. Rebuild all
consumers; suspended transaction tokens from v8 must not be reused with v9.

| Area | Rust API |
| --- | --- |
| Saga participants | `tpsagaenlist`, `tpsagaend`, `tpsagaget`, `tpsagaupdate`, `tpsagaleave`, `TpSagaCtl` |
| Transaction recovery | `tptxstatus`, `tptxrenew`, `TpTxStatus` |
| LRA coordination | `tptxsetinfo` (client id, coordinator URL), `tptxcomplete` (close / `TPTXC_ABORT`) |
| Global identifiers | `Xid`, `tpxidtostring`, `tpxidfromstring` |
| Participant join by XID | `tptranidfromxid` for `tpresume`; `tpsuspend(TPTXABORTONLY)` on failed work |
| Named XA resources | `tpopen2`, `tprmopen`, `tprmclose`, `tprmstart`, `tprmend`, `tpgetconnrm` |
| Tracing | `tptracecontextset/get`, `tptracestateset/get`, `tptracespanbegin/end`, `tptraceevent` |
| Context tags | `tpcontexttagset`, `tpcontexttagclear`, `tpcontexttagclearall` |
| Buffer/reply utilities | `tpbufcmp`, dynamically sized `tpexport`, `tpext_getreplyqfd` |
| Queue metadata | Output-only `TpQCtl::traceparent` |

A Saga is a pair of actions for work which is committed locally, outside of
the two-phase commit, for example a call to a web service. When the global
transaction commits, `tmsrv` calls the commit action, which confirms the work;
when it is rolled back or times out, `tmsrv` calls the rollback action, which
compensates it. See `tpsagaenlist(3)` for the full description.

A participant fills in a `TpSagaCtl`, registers it with `tpsagaenlist()` inside
the global transaction, does its local work and calls `tpsagaend()`. The
control keeps its own copy of the payload (up to 4096 bytes). The DLM and
scripting types work the same way: fields are set and read through methods.

```rust,no_run
use endurox_rs::{AtmiCtx, AtmiResult, TpSagaCtl, TpTxStatus, TPTXS_BRXID};

fn register(ctx: &AtmiCtx) -> AtmiResult<()> {
    ctx.tpopen()?;
    ctx.tpbegin(60, 0)?;
    let mut saga = TpSagaCtl::default();
    saga.set_saga_name("ORDER")?
        .set_saga_key("order-42")?
        .set_content_type("application/json")?
        .set_payload(br#"{"order":42}"#)?
        .set_commit_url("xatmi://ORDERCOMMIT")?
        .set_rollback_url("xatmi://ORDERCANCEL")?;
    ctx.tpsagaenlist(&mut saga, 0)?;
    // Perform the participant's local work here; on failure, abort the transaction.
    ctx.tpsagaend(&mut saga, 0)?;
    let mut status = TpTxStatus::default();
    status.set_flags(TPTXS_BRXID)?.set_branch_xid(&saga.branch_xid())?;
    ctx.tptxstatus(&mut status, 0)?;
    ctx.tpcommit(0)?;
    ctx.tpclose()
}
```

The `[@saga/ORDER]` section configures the Saga, including which URLs are
allowed; `tmsrv` and an XA driver must be configured as well.
`tests/11_saga/conf` contains a complete example with XATMI services as actions
and the dynamic null XA driver. The action services receive the `TMSAGA_*`
fields and must handle the same call being delivered more than once.

`tpsagaend()` ends the local work; the participant stays registered. When the
Saga configuration has `dlmspace`, it also releases the Saga lock of the
Distributed Lock Manager (DLM) of the Enduro/X Enterprise Edition. Call it even
without DLM, except with `TPSAGA_NOLOCK` in the control's flags.
`tpsagaleave()` removes the participant, so its actions are not called.

Other calls:

- `tpsagaget()` reads the registered URLs and settings by branch identifier.
- `tpsagaupdate()` replaces the payload and URLs while the transaction is
  active; with `TPSAGA_URLSONLY` it replaces only the URLs, also while the
  transaction completes.
- Set a Saga key to make a repeated registration safe: the same key returns the
  Saga already registered. A key reused with different data fails, unless
  `TPSAGA_UPDATE` is given, which replaces the Saga's data.
- `tptxstatus()` and `tptxrenew()` query a transaction and extend its timeout.
  Select the transaction by global XID, branch identifier or suspended
  `TpTranId`; these are three different identifiers.
- `tptxsetinfo()` stores the LRA client id and coordinator URL;
  `tptxcomplete()` closes or cancels an LRA outside the transaction.

`tptracespanbegin` returns a `TpTraceSpan`, valid only in the context which
started it; pass it to `tptracespanend`. End active spans in reverse order.
Manual spans default to internal. Use `TPTRACE_F_KIND_SERVER` for incoming
requests and `TPTRACE_F_KIND_CLIENT` for outgoing requests. For deferred work
use `TPTRACE_F_KIND_PRODUCER` to initiate it and `TPTRACE_F_KIND_CONSUMER` to
process it. Combining kinds returns `TPEINVAL`.

Request tags (`TPCTXTAG_REQ`) override thread tags, which override process
tags. A trace tag set in any scope updates only the current span. New spans
and logs read the stored tags for their destination. Clearing tags preserves
recorded attributes. Call `ctx.tpcontexttagclearall(TPCTXTAG_REQ)?` after
each request, independently of closing a request logfile.

`tpcontexttagset` with
`TPCTXTAG_LONG` takes the text of a decimal integer of a C long, which
observers such as the OpenTelemetry plugin export as a number; another value
fails with `TPEINVAL`. With `TPCTXTAG_FIELD` the JSON logfile writes the tag as
a field under its own key (e.g. the ECS field `http.request.method`) instead of
`labels.KEY`, with `TPCTXTAG_LONG` as a number. A key which the logfile writes
itself (e.g. `trace.id`, `message`), a part or continuation of such a key, or
one starting with `endurox.` fails with `TPEINVAL`. `tpcontexttagclear` and
`tpcontexttagclearall` accept neither flag. Native connection pointers
and reply descriptors are borrowed: do not free or close them.

The new numbered integration suites are `09_buffer_utilities`, `10_trace`,
`11_saga` and `12_multi_rm`. Their root Cargo tests run both default and
`ctx-send` clients and servers. Each fast scenario runs for NDRX_TEST_DURATATION seconds (default 10). They use
core services only and do not require a scripting provider or EE license.

# Native constants

Numeric XATMI and UBF constants are available at the crate root, including call
flags, conversation events, queue flags and `QME*` diagnostics, `BFLD_*` types,
VIEW conversion options and buffer limits. Values come from the Enduro/X headers
selected by `pkg-config`; cast-valued UBF sentinels are evaluated by the C compiler.

Error codes are `u32` and support both spellings: `TPEINVAL` or
`AtmiError::TPEINVAL`, `BNOTPRES` or `UbfError::BNOTPRES`, and `NEPRECOND` or
`NstdError::NEPRECOND`. Queue diagnostics stay signed to match
`TpQCtl::diagnostic()`; `BBADFLDOCC` is the signed recursive-path terminator.

```rust
use endurox_rs::{NstdError, NEPRECOND, TPNOABORT, TPNOCACHELOOK};

let flags: i64 = TPNOABORT | TPNOCACHELOOK;
let error = NstdError::new(NstdError::NEPRECOND, "condition changed");
assert_eq!(error.code, NEPRECOND);
```

Reserved constants are included under their native names. Their presence does
not imply that every Rust method accepts them; each method retains its documented
flag restrictions. DLM-specific constants remain in `endurox_rs::dlm`.

# Events, request logging and DLM

Event subscriptions require a destination service. Configure `TpEvCtl::set_name1`
and `set_flags(TPEVSERVICE)`, then call
`ctx.tpsubscribe(expression, filter, &ctl, flags)` from a server. `tppost` returns
the number of servers that consumed the event; `tpunsubscribe` returns the number
removed. `TPEVPERSIST` retains a subscription
when its destination service is unavailable.

Request logging uses `AtmiCtx::tplogsetreqfile(data, filename, filesvc)`, with optional
parameters. A UBF carries the request filename; a filename service can replace it,
including on a service failure. Use `tploggetbufreqfile`/`tplogdelbufreqfile` for that
field, `tploggetreqfile` for the active request log, and `tplogclosereqfile` to close
it. `tplogsetreqfile_direct` selects a file without a buffer, and `tplogclosethread`
closes thread loggers. Use a request filename distinct from the process log when
threads are involved. All three logging macros honor the context under `ctx-send`.

The `dlm` module exports the native `EX_DLM_*` fields and `NDRX_DLM_*` constants.
Prepare a request before calling the DLM service:

```rust,no_run
use endurox_rs::{AtmiCtx, TpDlmCtl, dlm::*};

fn lock(ctx: &AtmiCtx) -> Result<(), Box<dyn std::error::Error>> {
    let mut request = ctx.tpalloc_ubf(1024)?;
    request.bchg(EX_DLM_OP, 0, NDRX_DLM_OP_DLMCMD, true)?;
    request.bchg(EX_DLM_CMD, 0, NDRX_DLM_CMD_LOCK, true)?;
    request.bchg(EX_DLM_KEY, 0, "example-key", true)?;
    request.bchg(EX_DLM_LOCK_MODE, 0, NDRX_DLM_LM_EXCLUSIVE, true)?;
    let mut ctl = TpDlmCtl::default();
    ctl.set_dlmspace("MYSPACE")?.set_wait_time(2500)?;
    ctx.tpdlmmkcall(&mut request, &mut ctl)?;
    let mut reply = ctx.tpalloc_ubf(1024)?;
    ctx.tpdlmcall(&ctl.svcname(), &mut request, &mut reply, 0)?;
    Ok(())
}
```

`tpdlmacall` submits with native retries and returns a descriptor for `tpgetrply`;
`tpdlmconnect` retries conversation establishment. These are synchronous native
operations. `tpdlmtoutget` returns total/per-attempt milliseconds and block seconds;
`tpdlmattemptsget` returns the native attempt count. The core owns retry policy and
enforces `TPNOTRAN`. DLM operations require the native `tpdlmsv` service; the Rust
integration fixture validates the call protocol against a test service.

Preparation supports flat and pointer-command layouts, validates unique ownership,
and preserves partial changes on failure. The matching core must preserve nested
command pointers when preparation fails after reallocation (`libatmi/eeapi.c`).

# UBF occurrence search

`TypedUbf::bfindocc(field, &value, regex)` searches using the exact native field
type; `regex` enables full STRING regular-expression matching. No match returns
`BNOTPRES`. `bfindlast` returns `(occurrence, UbfFieldRef)` with borrowed variable-size
data. `bgetlast` returns `(occurrence, UbfValue)` with independent complex-buffer
copies; NULL PTR/VIEW occurrences return `BNOTPRES`. `AtmiCtx::bneeded(count, bytes)`
estimates UBF allocation size from a positive field count and total value size.

# Mapping Rust structures to UBF and VIEW

`UbfSerialize` / `UbfDeserialize` map named Rust structs to native UBF fields.
These are the binding's own derive traits, not implementations of the generic
`serde::Serialize` / `serde::Deserialize` traits. No async feature is required.
The repository's tests and examples use the dev-only `ubf_fields` helper crate.
Applications generate their own constants from their field table with
`mkfldhdr -m4`; the library does not export test fields or run `mkfldhdr` when
built as a dependency.

```rust,no_run
use endurox_rs::{AtmiCtx, UbfDeserialize, UbfSerialize};
use ubf_fields as f;

#[derive(Debug, PartialEq, UbfSerialize, UbfDeserialize)]
struct Item {
    #[ubf(field = f::T_LONG_FLD)]
    id: i64,
    #[ubf(field = f::T_STRING_FLD)]
    name: String,
}

#[derive(Debug, PartialEq, UbfSerialize, UbfDeserialize)]
struct Message {
    // Each Item occupies one inline BFLD_UBF occurrence, starting at zero.
    #[ubf(field = f::T_UBF_FLD, nested)]
    items: Vec<Item>,
    // Each present Item gets its own owned UBF allocation behind BFLD_PTR.
    // NULL occurrences preserve None entries, including a trailing None.
    #[ubf(field = f::T_PTR_FLD, ptr)]
    linked: Vec<Option<Item>>,
    // A fixed window: occurrences 2 and 3, preserving other occurrences.
    #[ubf(field = f::T_SHORT_FLD, occ = 2)]
    flags: [i16; 2],
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let ctx = AtmiCtx::new()?;
    let mut buffer = ctx.tpalloc_ubf(256)?;
    let message = Message {
        items: vec![Item { id: 1, name: "inline".into() }],
        linked: vec![Some(Item { id: 2, name: "pointer".into() }), None],
        flags: [3, 4],
    };
    buffer.ubf_write(&message, true)?; // Allow the UBF allocations to grow.
    assert_eq!(buffer.ubf_read::<Message>()?, message);
    Ok(())
}
```

The runnable [complex_ubf example](examples/complex_ubf.rs) also demonstrates
deep cloning and reading after the original buffer is dropped.

Use your application's generated field constants in place of the bundled test
fields. Nested structs can themselves contain scalar, inline UBF, pointer, and
VIEW fields, but an **inline** (`nested`) child must be pointer-free: a
sub-struct that owns `BFLD_PTR` targets has to be stored behind `ptr` instead,
because inline-embedding would byte-copy its pointers and share the targets.
`Box<T>` supports recursive structures, such as a
`#[ubf(field = ..., ptr)] next: Option<Box<Node>>` field. Generic structs and
borrowed fields for serialization are supported; deserialization produces owned
Rust values and leaves the native buffer readable.

| UBF field attribute | Storage and Rust mapping |
| --- | --- |
| `field = ID` | Scalar, `String`, `bool`, or `UbfCarray`; also `Option<T>`, `Vec<T>`, and `[T; N]` |
| `field = ID, nested` | `BFLD_UBF`, pointer-free child implements `UbfSerialize` / `UbfDeserialize` |
| `field = ID, ptr` | `BFLD_PTR` pointing to an owned UBF child |
| `field = ID, view` | `BFLD_VIEW`, child implements `ViewSerialize` / `ViewDeserialize` |
| `field = ID, ptr, view` | `BFLD_PTR` pointing to an owned VIEW child |
| `flatten` | Delegate a child struct to the same parent buffer at occurrence zero |
| `group` | Flat: a `#[ubf(group)]` child's fields feed from grouped occurrences of the parent's own fields; a `Vec`/array walks the occurrence per element |
| `field = ID, default` | Use Rust `Default` only when the starting outer occurrence is absent |
| `skip` | Ignore when writing; use Rust `Default` when reading |

`occ = N` (also spelled `occurrence`) selects the starting occurrence; the default
is zero. `size = N` selects the initial child allocation for `nested` and UBF
`ptr` mappings. Storage attributes also accept `Option<T>`, `Vec<T>`, and `[T; N]`.
For renamed dependencies, set `#[ubf(crate = "your_alias")]` or
`#[view(crate = "your_alias")]` on the struct.

Occurrences have explicit ownership rules:

- A scalar or struct writes one occurrence. An array writes exactly its fixed
  window and preserves occurrences outside that window.
- A vector reads all occurrences from its starting offset onward. Writing a
  shorter vector removes the stale tail. Avoid overlapping that suffix with
  another mapped field.
- A top-level optional field reads absence as `None`; writing `None` removes
  its occurrence and everything after it. In repeated pointer and embedded VIEW
  mappings, `Option<T>` instead uses a native NULL placeholder, preserving gaps.
- Repeated inline UBF and scalar fields have no unambiguous NULL marker.
  Wrap optional elements or inner collections in a mapped struct instead of
  using `Vec<Option<T>>` or `Vec<Vec<T>>` there. Use `UbfCarray(Vec<u8>)` for one
  binary field; `Vec<u8>` means repeated numeric occurrences.

Integer mappings check signedness and range, including the native field width;
unsigned values must fit the signed XATMI long representation. Booleans use
exactly 0 and 1. Invalid child contents return an error even with `default`.
Errors include the mapped struct/field path. Writes can partially update a
buffer on error; build a fresh buffer when an all-or-nothing update is needed.

### Flat groups (`#[ubf(group)]`)

`nested`/`ptr`/`view` give each sub-struct its own sub-buffer. A flat **group**
instead lays a sub-struct out directly in the parent buffer: each of its fields
occupies the same occurrence column, so a `Vec` of them maps to the classic
"struct of arrays" UBF layout with no `BFLD_UBF`/`BFLD_PTR` at all. Opt a struct
in with a container `#[ubf(group)]`, then map it flat with a field-level
`#[ubf(group)]`:

```rust
#[derive(UbfSerialize, UbfDeserialize)]
#[ubf(group)]                                   // this struct can lay out flat
struct Account {
    #[ubf(field = f::T_ACCT_NO_FLD)]  number: String,   // anchor (first field)
    #[ubf(field = f::T_ACCT_BAL_FLD)] balance_cents: i64,
}

#[derive(UbfSerialize, UbfDeserialize)]
struct Customer {
    #[ubf(field = f::T_CUST_ID_FLD)] id: i64,
    #[ubf(group)] accounts: Vec<Account>,       // account i ⇄ occurrence i
}
```

`account[i].number` is `T_ACCT_NO_FLD[i]`, `account[i].balance_cents` is
`T_ACCT_BAL_FLD[i]`, and so on, all in one flat buffer. On read the element count
comes from the group's **anchor** — its first mapped field — so that field must
be present once per element; writing a shorter vector truncates every group
field's tail. A group element may still redirect one of its *own* fields into a
per-element sub-buffer with `nested`/`ptr`/`view` (each such field takes one
occurrence per element). Every member must occupy exactly one occurrence;
vectors, arrays and optional scalar/inline-UBF members are rejected in a group.
Wrap those values in a nested struct. Optional pointer/VIEW members use NULL
placeholders, including when they are the anchor. A member's `occ` offset is
added to the group's base for writing, reading and tail cleanup; the anchor's
offset is excluded from its row count. Negative or overflowing offsets return
an error before the group is written.

A group may not contain another `group` or `flatten` field,
because a flat buffer has only one occurrence axis. Because a group is plain
occurrences (no pointers), it marshals across `tpcall` intact.

## Compiled VIEW layouts

Derive `ViewSerialize` and `ViewDeserialize` for a struct matching a compiled
Enduro/X VIEW. Field names default to Rust member names; override them with
`#[view(field = "native_name", occ = N)]`. `flatten` and `skip` are also available.
The layout must be compiled and loaded through the usual `VIEWDIR` / `VIEWFILES`
configuration; the derive does not generate a native layout.

```rust
use endurox_rs::{UbfDeserialize, UbfSerialize, ViewDeserialize, ViewSerialize};
use ubf_fields as f;

#[derive(ViewSerialize, ViewDeserialize)]
#[view(name = "POSITION")]
struct Position {
    id: i64,
    samples: Vec<i64>,
    note: Option<String>,
}

#[derive(UbfSerialize, UbfDeserialize)]
struct Positions {
    #[ubf(field = f::T_VIEW_FLD, view)]
    inline: Vec<Position>,
    #[ubf(field = f::T_PTR_FLD, ptr, view)]
    linked: Option<Position>,
}
```

For example, the corresponding VIEW source can be:

```text
VIEW POSITION
# type  cname    fbname count flags size null
long    id       -      1     -     -    -
long    samples  -      8     C     -    -
string  note     -      1     -     64   -
END
```

Use `TypedView::view_write` / `view_read` for standalone VIEW buffers. Variable
length vectors require a native `C` count indicator, unless they fill the entire
declared array. Binary fields use `UbfCarray`; add an `L` length indicator to
preserve variable byte lengths. Optional VIEW members use the layout's NULL
sentinel: `None` requires one, and `Some(value)` equal to that sentinel is rejected
because it could not round-trip distinctly. Fixed arrays can contain optional
members and use the declared occurrence capacity.

## Buffer ownership

The parent owns pointer targets created by these mappings. Replacing a pointer,
removing optional fields, or shortening a collection frees the removed owned
targets, including pointers inside embedded UBFs. Inline-embedding (`nested`) a
UBF that itself owns `BFLD_PTR` targets is rejected, because the inline copy
would share those targets with the consumed original; store such sub-structures
behind `ptr`. Reads validate native buffer types and do not extract targets.
Nested structure reads reject cycles and traversal beyond 128 child levels.

`TypedUbf::deep_clone()` copies inline fields and recursively allocates independent
pointer targets. Shared targets are copied separately; cyclic or excessively
deep graphs return an error. Destructive owned edits reject shared/cyclic native
pointer graphs so that a surviving occurrence cannot become dangling. Clone an
acyclic shared graph before editing. Native-style shallow copying still rejects
pointer fields. `UbfAdhoc` can serialize an unmapped embedded UBF (including one
that owns pointers) by deep copy; use `ubf_read_adhoc` for scoped access when
reading it.

`IntoUbfValue::into_ubf_value` and `IntoViewValue::into_view_value` return
`UbfResult`. Unsigned `u16` values are promoted without changing their sign;
`u64`/`usize` values above `i64::MAX` fail with `BEINVAL` before writing. Custom
implementations must return `Ok(value)` or a conversion error.

`TypedUbf::bextread` uses native parsing for escapes, comments, commands, numeric
field identifiers, and nested UBF/VIEW values. Allocate sufficient destination
capacity first. Parsing errors may leave earlier fields updated, without
replaying the input.

# Scripting plugins

An application can run scripts with typed buffers, in a similar way as it calls
services, and scripts can call Rust closures. The interpreter comes from a
scripting plugin configured with `NDRX_PLUGINS`, for example the Python plugin
of `endurox-python`; Rust does not link Python itself. Create a VM with
`AtmiCtx::tpscrinit`; the other functions are methods of the returned `TpScrVm`.
See the runnable [scripting example](examples/scripting.rs).

The [Tokio scripting example](examples/scripting_tokio.rs) creates, executes and
closes its VM inside `spawn_blocking`, then returns owned bytes to the async task.
Run it with `cargo run --features tokio --example scripting_tokio` in the same
configured environment. No native buffer or VM crosses an `.await` boundary.

```rust,no_run
use endurox_rs::{AtmiCtx, TpScrBuffers, TpScrSlot, NDRX_TPSCR_FLAT};
# fn example() -> Result<(), Box<dyn std::error::Error>> {
let ctx = AtmiCtx::new()?;
ctx.tpinit()?;
let mut vm = ctx.tpscrinit(None, 0)?;
vm.tpscrregcb("host", |call, args| {
    args.set(TpScrSlot::Output,
             Some(call.context().tpalloc_carray(b"hello from Rust")?))
}, 0)?;
vm.tpscrloadstr("example",
    "def main(name, param, incoming, flags):\n    return host(param, incoming, flags)\n",
    NDRX_TPSCR_FLAT)?;
let mut buffers = TpScrBuffers::new(&ctx);
vm.tpscrexec("example", &mut buffers, 0)?;
let output = buffers.take(TpScrSlot::Output)?.unwrap();
assert_eq!(output.as_bytes(), b"hello from Rust");
# Ok(())
# }
```

- `TpScrBuffers` holds the parameter, input and output buffers of a call.
  `set` puts a buffer in place, `alias` uses one buffer in two places, and
  `take` takes a buffer out. `edit` and `edit_ubf` change a buffer in place.
  A buffer which is both input and output is freed once.
- After `tpscrexec`, also after an error, `TpScrBuffers` holds the current
  buffers: a script may resize or replace them, and may return output on
  failure. `TpScrError` contains the XATMI error code and the script's error
  code.
- Byte views show CARRAY data and STRING/JSON text. UBF and VIEW buffers are
  read through their typed accessors.
- `tpscrcomp` returns an owned `Vec<u8>` and immediately releases native
  compiler storage. The bytes outlive the VM/context and can move between
  threads. Pass them directly to `tpscrload`. Load only trusted code.
- `tpscruninit` closes the VM; dropping it does the same.
- Closures may capture Rust state. In a callback, `call.context()` gives the
  current `AtmiCtx`; a callback may also set the script error or run another
  script of the same VM. A panic in a callback becomes a script failure.
- A VM stays on the thread which created it (`TpScrVm` is neither `Send` nor
  `Sync`); this is stricter than the C API. A local async task may keep it
  across `.await`.
- `tpscrinit(None, 0)` uses the plugin defaults.
  `TpScrCfg::engine(NDRX_SCR_INITSTRING_PYTHON)` makes it fail when the plugin
  is not the Python one. With `Some(&mut cfg)`, `cfg.compformat()` returns the
  format of the code the VM compiles; store it with compiled code and
  recompile on a mismatch.

The scripting integration fixture checks `ENDUROX_TPSCRIPT_PLUGIN`, installed
Python packages discoverable by interpreters on `PATH` (including user site
packages), then the sibling Python binding's build/source directories. `PYTHON`
selects the first interpreter to probe. It prints the selected shared object;
check this path when an old installation behaves differently from current
plugin source. Missing-plugin errors are tested independently. If no Python
plugin is found, the language integration portion reports a skip.

# Runtime modes

The default build has no async-runtime dependency. Use `AtmiCtx::tpcall` for
the normal blocking XATMI call path, or `AtmiCtx::tpacall` plus
`AtmiCtx::tpgetrply` when managing Enduro/X call descriptors directly.

Async support uses a runtime-neutral call state machine with an explicitly
selected reply-fd driver. Async features also enable `ctx-send`, ensuring each
adapter owns a distinct Enduro/X Object API context. Tokio-native integration
is optional:

```toml
[dependencies]
endurox-rs = { version = "0.1", features = ["tokio"] }
tokio = { version = "1", features = ["macros", "net", "rt", "time"] }
```

For an executor-independent driver backed by the `async-io` reactor instead:

```toml
endurox-rs = { version = "0.1", features = ["async-io"] }
```

The `async-io` adapter's futures can be polled by Tokio, smol, async-std, or
another standard Rust executor. Enabling both `tokio` and `async-io` is also
supported; the adapter type determines which reactor a context uses.

Async waiting requires an Enduro/X build whose `ndrx_config.h` selects
`EX_USE_EPOLL` or `EX_USE_KQUEUE`. On other queue backends adapter construction
returns `TPEINVAL`; use the blocking API from the runtime's blocking-task
facility and create the complete `AtmiCtx` inside that task.

`AtmiCtx` is deliberately `!Sync`, so its async call futures are `!Send`. Await
them directly on a current-thread runtime or a `tokio::task::LocalSet`, rather
than passing them to `tokio::spawn`:

```rust,no_run
use endurox_rs::AtmiCtx;

#[tokio::main(flavor = "current_thread")]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let ctx = AtmiCtx::new()?;
    ctx.tpinit()?;
    let ctx = ctx.into_tokio()?;

    let request = ctx.tpalloc_carray(b"request")?;
    let mut response = ctx.tpalloc_carray(&[])?;
    ctx.tpcall("MY_SERVICE", &request, &mut response, 0).await?;

    drop(response);
    drop(request);
    ctx.tpterm()?;
    Ok(())
}
```

Async `tpcall`, `tpacall`, and `tpgetrply` take the same arguments as their
blocking counterparts and must be awaited. There is no per-call timeout
argument: timeouts come from `NDRX_TOUT`, `tptoutset` and `tpsblktime`. The
adapter captures the effective deadline before the first send attempt, and
retains it through queue waiting and reply collection. For a one-off override,
use the same idiom
you would use before a blocking call:

```rust,no_run
# use endurox_rs::{AtmiCtx, TPBLK_NEXT};
# async fn f(ctx: &endurox_rs::TokioAtmiCtx, req: &endurox_rs::TypedBuffer<'_>,
#            rsp: &mut endurox_rs::TypedBuffer<'_>) -> Result<(), endurox_rs::AtmiError> {
ctx.tpsblktime(3, TPBLK_NEXT)?;
ctx.tpcall("MY_SERVICE", req, rsp, 0).await?;
# Ok(())
# }
```

Both async drivers handle full destination queues without blocking the executor
in the native queue send. Native send attempts use `TPNOBLOCK`; when the queue is
full, ordinary calls yield through timer waits of 1, 2, 4, 8, then at most 16 ms
before another attempt. These are timer-based retries, not destination-writable
notifications. Other tasks can run during each wait. Only send-side `TPEBLOCK`
is retried; successful sends and other errors are never resubmitted. The adapter
also drains and routes pending replies while waiting for send space, preventing
a full client reply queue from blocking the service that must consume requests.

Explicit `TPNOBLOCK` requests make just one send attempt and return `TPEBLOCK`
immediately if the destination queue is full. For `tpcall`, a successful send
still awaits its reply; for `tpgetrply`, `TPNOBLOCK` continues to mean “return
immediately if no reply is available.” `TPNOTIME` disables the adapter deadline;
dropping a future still cancels its waiting.

Submit and collect separately with:

```rust,no_run
# use endurox_rs::{TokioAtmiCtx, TypedBuffer, AtmiError};
# async fn submit(ctx: &TokioAtmiCtx, request: &TypedBuffer<'_>,
#                 response: &mut TypedBuffer<'_>) -> Result<(), AtmiError> {
let mut cd = ctx.tpacall("MY_SERVICE", request, 0).await?;
ctx.tpgetrply(&mut cd, response, 0).await?;
# Ok(())
# }
```

`AsyncAtmiCtx::tpacall` is now awaitable; update older adapter call sites to add
`.await`, or use `try_tpacall` for one immediate send attempt. `tpacall_async` is
an alias for the awaitable method. `AtmiCtx::tpacall` remains the native synchronous
submission API. With `TPNOREPLY`, async submission returns zero once sent.

`AsyncAtmiCtx::tpsprio(priority, flags)` configures the next async submission,
including `try_tpacall`. Use flags 0 for a relative priority or `TPABSOLUTE` for
an absolute priority from 1 to 100. The setting is consumed when the submission
is first polled. Its resolved absolute priority is kept across retries, and a
priority configured by another task remains available for that task's next
submission. These adapter settings apply to async submissions; configure native
operations invoked through `context()` with `context().tpsprio(...)`. Converting
back with `into_inner()` transfers an unused adapter priority to the native
context.

Concurrent async calls on one context share a single reactor registration.
Replies are demultiplexed by call descriptor using `tpgetrply(TPGETANY)`, so a
reply wakes the future waiting for it. Synchronous operations made through
`context()`, a retained context reference, or `Deref` may move replies into
Enduro/X's memory queue. On return they wake the adapter to drain that queue;
the notification itself makes no native calls and preserves diagnostics.
Synchronous calls still block their executor thread while running.

Dropping a send future while it waits for queue space stops all further attempts.
Dropping `AsyncAtmiCtx::tpcall` after submission cancels its call descriptor; dropping
`AsyncAtmiCtx::tpgetrply` leaves its caller-owned descriptor pending so it can
be awaited again, collected with `TPGETANY`, or cancelled explicitly. A
nonblocking receive that returns `TPEBLOCK` also releases its temporary claim.
Explicit `AsyncAtmiCtx::tpcancel` wakes a collector with `TPEBADDESC`, including
when it used `TPNOTIME`. Its descriptor stays reserved until that collector
consumes the cancellation or is dropped.
Concurrent waits for the same descriptor return `TPEPROTO`; a pending `tpcall`
retains exclusive ownership of its reply. Multiple adapters may share one
executor thread; each owns a separate Enduro/X context and reply queue.

The generic form is `AsyncAtmiCtx<D>`, where `D: AsyncReplyDriver`. The provided
drivers are `TokioReplyDriver` and `AsyncIoReplyDriver`. Because the adapter
owns `AtmiCtx`, a context cannot accidentally be registered with two reactors.

# Reply buffer types

Existing calls with separate buffers remain unchanged:

```rust,ignore
ctx.tpcall("SERVICE", &request, &mut reply, 0)?;
```

Use `tpcall_inplace` to send and receive through one owned buffer:

```rust,no_run
# use endurox_rs::{AtmiCtx, AtmiResult};
# fn example(ctx: &AtmiCtx) -> AtmiResult<()> {
let mut data = ctx.tpalloc_ubf(1024)?;
ctx.tpcall_inplace("SERVICE", &mut data, 0)?;
# Ok(())
# }
```

Both forms also exist on `AsyncAtmiCtx`, where they are awaited. In-place calls
retain the same flag, deadline, retry and cancellation behavior. Native growth
or error replies update the original owner; the binding does not clone the
request payload. A `TypedBuffer` can change type; a `TypedUbf` stays UBF.

Synchronous and async `tpcall`/`tpgetrply` accept either `TypedBuffer` or
`TypedUbf` through `ReplyBuffer`. `TypedUbf` automatically requires `TPNOCHANGE`:
a different reply type, including NULL, returns `TPEOTYPE` and preserves the
UBF destination. It can still grow or relocate. `TypedUbf` has its own
`tprealloc` and UBF mutation methods; it does not expose `DerefMut` to a generic
buffer that could change type.

For a service returning different buffer types, receive into `TypedBuffer`
without `TPNOCHANGE`, inspect `tptypes()`, then use `TypedUbf::from_typed` or
`TypedView::from_typed` as appropriate. `TypedUbf::into_inner()` gives up the
UBF restriction without copying the payload. Conversion back validates the
allocation type. A service failure may still update the reply buffer.

Queue `msgid()` and `corrid()` return references to the complete 32-byte binary
IDs, including embedded zeroes. The setters accept up to 32 bytes and pad
shorter IDs with zeroes. Use the whole returned ID for dequeue-by-msgid.
UBF `bboolev`, `bfloatev`, `bcmp` and `bsubset` return `UbfResult` so native
errors remain distinct from false, unequal, or a numeric result of -1.

# Server dispatch threads

`AtmiCtx::tp_run` enables Enduro/X's multithread-capable integration mode. When
`maxdispatchthreads` is greater than one, `mindispatchthreads` worker threads
are created and service callbacks may execute concurrently on any of them.
Each callback receives a worker-local `AtmiCtx`; with `ctx-send` it temporarily
uses that worker's OAPI context and restores the worker TLS before returning.
With `maxdispatchthreads=1`, callbacks stay on the `tp_run` main thread and use
the owning server context; worker init/done hooks are intentionally not called.
With `mindispatchthreads=1` and `maxdispatchthreads>1`, one worker is created and
its thread init/done hooks are called normally.

Rust integration also uses `ATMI_SRVLIB_NOLONGJUMP`, so `tpreturn` and
`tpforward` return through Rust normally instead of performing a C `longjmp`
across Rust stack frames. Service handlers must protect any shared application
state because the same handler function can run concurrently.
If a handler retains its request and replies/forwards with a different buffer,
the binding defers the native operation until the handler returns. Returning
the request itself, or dropping it before replying, sends immediately. Only
the first reply is sent. An invalid forward name sends a failure reply.

Without `ctx-send`, all `AtmiCtx` handles on a thread share a native session.
Dropping a secondary handle no longer terminates another live handle's session;
explicit `tpterm()` still terminates it immediately.

# Documentation builds

All builds, including `cargo doc --no-deps --all-features`, generate bindings
from the installed Enduro/X headers into Cargo's `OUT_DIR`. Generated bindings
are build artifacts and are not checked into Git. Documentation builds require
the same native dependencies as ordinary builds.
Tests and examples using the dev-only field helper run from a repository checkout.

# Testing

Sync mode tests:

```
$ cargo test
```

Context-migration tests:

```
$ cargo test --features ctx-send
```

Tokio API tests:

```
$ cargo test --features tokio
```

Executor-independent async API tests:

```
$ cargo test --features async-io
```

Stress scenarios use NDRX_TEST_DURATATION in whole seconds, defaulting to 10
when unset or empty. Invalid, nonpositive or out-of-range values fail the test.
Each scenario completes its current operation/cycle before stopping and reports
the completed count and elapsed time. Waiting/recovery cases keep their bounded
single-pass sequence. Use NDRX_TEST_DURATATION=1 for a short check or 300 for load.
Native test clients suppress expected-error chatter; servers retain error logs.
Use the existing Enduro/X logging configuration for a short verbose diagnosis.

Saga registration accepts an optional timeout in seconds (zero adds no limit).
The first registration bounds the global deadline and subsequent renewals;
lookup returns the original timeout and updates preserve it.
