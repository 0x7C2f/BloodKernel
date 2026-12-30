# BloodKernel

Early microkernel architecture scaffold for [BloodOS](https://github.com/0x7C2f/BloodOS), written in [Blood](https://blood-lang.org) (`0.0.26`).

## Current Scope
- Address and page range primitives (`PhysAddr`, `VirtAddr`, `PageRange`)
- Task table and round-robin `Scheduler` prototype
- Unit-tested host-mode simulation (`blood test`)

## Planned Milestones
- Multiboot2 / Limine x86_64 freestanding boot stub
- Physical frame allocator and 4-level paging
- Interrupt descriptor table (IDT), APIC timer, and syscall dispatch
- Capability-based IPC feeding BloodOS userspace (`BloodCompositor`, `BloodTerminal`, `bloodshell`)

## Build & Test
```sh
blood check
blood test
blood run
```
