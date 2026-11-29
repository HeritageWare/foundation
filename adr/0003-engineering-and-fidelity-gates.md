# ADR 0003: Engineering and fidelity gates

Status: Proposed.

All five gates are mandatory for Visual FoxPro 9.0 SP2, dBASE II and III, CA-Clipper 5.2e, and Lotus 1-2-3 Release 2.x. Use them to review compatibility claims, roadmap packets, and release readiness.

## Gate 1 — Anti-Simulation Gate

A command, method, formula, or UI action qualifies as `partial` or `implemented` only when it executes through the production pipeline. Use the parser and AST or IR for source and formulas, the product runtime for evaluation and dispatch, and the data session or workbook state for data operations. Route UI actions through the same runtime and state as the equivalent user commands. Reject sample-specific pattern matching, mocked output, and unwired UI controls as evidence of implementation.

## Gate 2 — Authentic Launchability Gate

Provide and keep passing a conformance check for each product's authentic historical interactive entry point before expanding auxiliary batch CLI tools.

| Product | Interactive entry point |
| --- | --- |
| Visual FoxPro 9.0 SP2 | `_SCREEN` and a working `Command` window. |
| dBASE II and III | The `.` dot prompt for the selected profile. |
| CA-Clipper 5.2e | An interactive 80×25 DOS text UI. |
| Lotus 1-2-3 Release 2.x | An interactive 80×25 spreadsheet grid with the `/` command menu. |

Use the [shared DOS console boundary](0004-shared-dos-console-boundary.md) for the three DOS products.

## Gate 3 — UI / TUI Layout Fidelity Gate

Match the target's window anatomy, tabs, toolbars, button placement, status bars, and historical keybindings before adding modern polish. Host shells may display platform-native accelerators such as Cmd on macOS and Ctrl on Windows and Linux where the action semantics are identical. Isolate features absent from the reference product, label each **Heritage Extension**, and expose it only by opt-in.

## Gate 4 — Evidence & Conformance Tiering Gate

Qualify every implementation claim. Every conformance case in every repository must declare an `evidence_class` of `implemented-unverified`, `spec-backed`, or `reference-verified`. Synthetic self-tests qualify as `implemented-unverified` and are ineligible to close roadmap packets. `spec-backed` cases derive expected results from published documentation and cover applicable errors and edge cases. `reference-verified` cases compare results against a recorded licensed reference build and include bidirectional round-trips for writable formats. CI must reject contradictions between documentation, cases, and roadmap status. See the [conformance and CI plan](../CONFORMANCE.md).

## Gate 5 — Cross-Platform Native Build & Opt-in Extensions Gate

Keep three distinct layers.

1. **Core Engine.** Implement strict historical behavior in portable Rust and run it by default.
2. **Host/UI shell.** Provide native Linux x86-64 and ARM64, macOS ARM64, and Windows x86-64 builds. Keep platform input, rendering, and integration in the shell.
3. **Modern Extensions.** Require explicit opt-in. Keep extension behavior isolated and preserve strict-mode semantics. Heritage Native Build is an extension for standalone native macOS, Ubuntu, and Windows application builds that require neither Windows nor .NET build dependencies.
