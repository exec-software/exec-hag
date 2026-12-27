<!--
Copyright (C) 2008 - 2026 Execute Software.  All rights reserved.
SPDX-License-Identifier: MIT
-->

# HAG

HAG is a Rust library for enforcing memory limits across allocations. A kernel
can track bytes before it has a heap. A desktop application can share a budget
across threads and automatically return capacity when an allocation is released.

On Linux, HAG can also discover AMD GPUs, allocate device buffers, and check
host access to those buffers. The portable accounting API has no external
dependencies and runs without a GPU.

[API source](src/lib.rs) · [Development guide](docs/development.md) ·
[Native compute contract](docs/native-compute.md) ·
[Support Execute Software on Ko-fi](https://ko-fi.com/execsoftware)

## Reserve memory in Rust

Use Rust 1.85 or newer. With this repository checked out beside your application,
add the following dependency to the application’s `Cargo.toml`.

```toml
[dependencies]
exec-hag = { path = "../exec-hag" }
```

This example shares a 1 KiB limit between two callers. A rejected reservation
leaves the balance unchanged. Dropping the first reservation frees the capacity
for the second caller.

```rust
use exec_hag::budget::MemoryBudget;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let budget = MemoryBudget::new(1024);
    let worker = budget.clone();
    let first = budget.reserve(768)?;

    assert!(worker.reserve(512).is_err());
    assert_eq!(budget.current_bytes(), 768);

    drop(first);
    let second = worker.reserve(512)?;
    assert_eq!(budget.current_bytes(), 512);
    drop(second);
    assert_eq!(budget.current_bytes(), 0);
    Ok(())
}
```

A reservation tracks a charge. Your code allocates the storage and holds the
reservation until that storage can safely be released. `MemoryBudget::new(0)`
has zero capacity. Use `MemoryBudget::unlimited()` for checked accounting
without a fixed ceiling.

## Choose a build

| Cargo configuration | Available API |
| --- | --- |
| Default (`std`) | Shared `MemoryBudget`, owned reservations, and standard error integration |
| Defaults off | `core`-only `BudgetCounter` and borrowed reservations |
| Defaults off, `alloc` enabled | Shared budgets and owned reservations on `no_std` systems with a heap |
| `linux-drm` | Linux AMDGPU discovery, device queries, GEM allocation, and checked host access |
| `native-probe` | The Linux transport plus an opt-in fixed shader probe |
| `native-compute` | The probe plus an experimental serial queue for trusted shader programs |

For a freestanding target with 64-bit atomics, set `default-features = false`
on the dependency. A static counter can operate before the allocator starts.

```rust
use exec_hag::budget::{BudgetCounter, BudgetError};

static DEVICE: BudgetCounter = BudgetCounter::new(64 * 1024 * 1024);

fn with_budget(bytes: u64, work: impl FnOnce()) -> Result<(), BudgetError> {
    let _reservation = DEVICE.reserve(bytes)?;
    work();
    Ok(())
}
```

Here, `work` must finish using the storage before it returns. For asynchronous
device work, keep the charge until completion is confirmed.

## Linux device access

The transport opens DRM render nodes through the kernel’s AMDGPU interface.
It requires no Vulkan, Mesa, ROCm, or libdrm userspace runtime.
`AmdGpuDevice::discover_report()` returns discovery and rejection diagnostics
without allocating GPU buffers. HAG charges page-rounded allocations before
requesting storage from the kernel.

**GPU execution is experimental.** The [recorded hardware tests](docs/native-compute.md#historical-qualification)
cover specific programs on AMD device `0x1586`, GC `11.5.1`.
`implementation_status()` reports compiled functionality without probing the
machine. Its `native_compute` flag remains false, and `require_native_compute()`
returns an error. Applications must explicitly select the experimental queue.

A queue accepts up to 32 programs in 32 KiB of shader storage and three guarded
data slots of up to 4 GiB minus 4 KiB each. Actual allocations also depend on
the budget and available memory. Only submit audited GFX1151 shader code.
Uncertain completion or cleanup prevents reuse and retains the charges.
A timeout or process exit does not guarantee cancellation of GPU work.

### C interface

Build the separate C ABI crate on Linux.

```sh
cargo build --locked --release -p exec-hag-capi
```

Include [`exec_hag.h`](include/exec_hag.h) and link `libexec_hag.so` or
`libexec_hag.a` from Cargo’s release directory. Serialize calls on each opaque
queue handle, including queries and close. In C, `budget_bytes = 0` selects
an unlimited budget. See the [ownership and error rules](docs/native-compute.md#c-interface)
before opening a queue.

## Build and test

Run the hardware-free suites from the repository root.

```sh
cargo test --locked --no-default-features
cargo test --locked --all-features
cargo test --locked -p exec-hag-capi
```

The [development guide](docs/development.md) covers freestanding builds and
Linux header checks. Hardware tests have a separate [probe procedure](docs/native-probe.md).
See the [backend roadmap](docs/native-backend.md) and
[downstream inference requirements](docs/exact-inference.md) for coverage.
Cargo excludes the archived implementation in [`legacy/`](legacy).

## Contributing and license

[Contributing](CONTRIBUTING.md) · [Contributors](CONTRIBUTORS.md) ·
[Security](SECURITY.md) · [Publication checklist](docs/publication.md)

The [repository version](VERSION) and Cargo API version advance independently.
HAG is available under the [MIT License](LICENSE) with
[third-party notices and exceptions](thirdparty.md).

[Enterprise licensing and support](mailto:admin@executesoftware.com)

## Source package

[Package HAG with Djinn](docs/djinn.md).
