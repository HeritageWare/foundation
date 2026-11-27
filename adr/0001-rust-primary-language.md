# ADR 0001: Use Rust as the primary implementation language

Status: Accepted by the founder in handoff v0.3.

Use stable Rust for runtimes, compilers, interpreters, storage engines, parsers, spreadsheet engines, and command-line tools. Keep Cargo workspaces within repositories. Start with interpreters and deterministic conformance tests. Keep the Lotus engine independent of xBase. Share primitives only after semantics are proven across dialects. Non-Rust implementation exceptions require a separate ADR and founder approval.

Model historical widths, encodings, byte ordering, dates, error behavior, and rounding explicitly. Prefer safe Rust. Isolate and review necessary FFI and unsafe code. Keep Visual FoxPro GUI toolkit selection for a separate ADR. Evaluate native compilation after interpreter compatibility establishes a baseline.

Draft bootstrap baseline for the first code-bearing repositories: Rust edition 2024, pinned toolchain 1.99.1, and initial MSRV 1.99.1. Treat each change to the pin or MSRV as deliberate and verify the declared MSRV in CI. The candidate pin was verified on the setup Mac; establish hosted runner results when CI is enabled. There are no Rust crates in Phase 0.
