# Roadmap

Phase 0 is complete. The public organization, nine repositories, and verified HTTPS website are live. [Phase 0 milestone](https://github.com/HeritageWare/foundation/milestone/1) · [Website](https://heritageware.dev/)

The published development slices provide runnable CLIs for all four products. The compatibility suite runs synthetic CLI smoke cases and reports evaluated cases and known gaps. Those cases qualify as `implemented-unverified`.

| Product | Published development slice |
| --- | --- |
| Visual FoxPro | VFP PRG, DBF, SQL, project and form workflow, and signed navigation in one read-only work area. |
| dBASE | DOS dBASE III non-memo DBF inspection, physical records, and read-only navigation with cursor flags. |
| Clipper | Standalone source interpreter with same-file procedures, positional arguments, and scalar functions. |
| Lotus 1-2-3 | Read-only WK1 integer, numeric, label, and formula records with cached numeric results and error labels. |

| Phase | Scope | Completion evidence |
| --- | --- | --- |
| 0. Foundation setup | Audit the organization, confirm licensing, establish governance, prepare profile and website, and inventory repositories. | Published repositories and verified settings, or listed owner actions for domain setup. |
| 1. Research and conformance | Identify exact reference builds and usage rights, document independent implementation, design conformance, and establish CI. | Versioned reference manifests, accepted ADRs, synthetic cases, and platform-specific CI results. |
| 2. First Visual FoxPro vertical slice | Run a small PRG subset and inspect a synthetic VFP DBF with a read-only native CLI. | Reproducible results, documented errors and semantics, and evidence-backed compatibility rows. |
| 3. Data engine and object model | Expand VFP SQL, work areas, data semantics, and object model. Begin Lotus format research and dBASE III vertical slice as capacity permits. | Reference-backed behavior and format tests, including corruption and round-trip checks before enabling writes. |
| 4. Forms and other historical profiles | Run an independently authored VFP form and develop Lotus, dBASE II, and Clipper slices as capacity permits. | Reproducible form events and data binding, representative original-style workflows, and cross-platform tests. |

The release target is Visual FoxPro 9.0 SP2. The DOS tracks cover dBASE II and III as distinct profiles, CA-Clipper 5.2e, and Lotus 1-2-3 Release 2.x with WK1. Start dBASE conformance with DOS dBASE III. Track dBASE II on CP/M separately. Record the exact builds and patches before assigning reference evidence to a case. Releases require founder approval.

## P0–P3 delivery tracks

Apply the [engineering and fidelity gates](adr/0003-engineering-and-fidelity-gates.md) to each track. Close a roadmap packet only when passing cases cover its required behaviors with `spec-backed` or `reference-verified` evidence, subject to any stronger requirement in the packet. Record the case IDs and evidence classes using the [conformance plan](CONFORMANCE.md).

| Track | Scope | Completion evidence |
| --- | --- | --- |
| P0. Visual FoxPro 9 structural UI | Launch into `_SCREEN` with a working `Command` window. Match the historical window anatomy, tabs, toolbars, button placement, status bars, and keybindings for the project and form workflows in scope. | Native launch and layout checks, a command executed through the production runtime, and passing cases for the wired project and form workflows. [Product](https://github.com/HeritageWare/heritage-foxpro) |
| P1. Visual FoxPro runtime and `DataSession` | Unify execution and data-session behavior across the `Command` window, PRG, project startup, and form events. Route SQL and cursor operations through the shared runtime and the active data session. | Equivalent commands, queries, and navigation produce consistent results and errors across entry points. Exercise work area state, project startup, and form events. [Product](https://github.com/HeritageWare/heritage-foxpro) |
| P2. Heritage Native Build | Provide an opt-in **Heritage Extension** for standalone native Visual FoxPro application builds on macOS, Ubuntu, and Windows without Windows or .NET build dependencies. Keep strict mode as the default. | Build and launch a representative application on the native CI matrix and verify that its strict-mode behavior remains consistent. [Product](https://github.com/HeritageWare/heritage-foxpro) |
| P3. DOS interactive v0.1 baselines | Launch each DOS product through the [shared DOS console](adr/0004-shared-dos-console-boundary.md) and exercise it with `compatibility-suite` v2 interactive manifests. | Pass the launch, input, screen, and exit cases for each product workflow below. [Suite](https://github.com/HeritageWare/compatibility-suite) |

The P3 baseline exercises an 80×25 session for each DOS product.

| Product | Interactive v0.1 workflow |
| --- | --- |
| dBASE | Launch at the `.` dot prompt, execute a supported command, and verify the resulting prompt, output, or error. Use separate cases for the DOS dBASE II and III profiles, starting with III. [Product](https://github.com/HeritageWare/heritage-dbase) |
| Clipper | Launch a Clipper program in the 80×25 DOS text UI and exercise its keyboard and screen operations through the interpreter. [Product](https://github.com/HeritageWare/heritage-clipper) |
| Lotus 1-2-3 | Launch into the 80×25 grid, navigate cells, and invoke a supported command from the `/` menu. [Product](https://github.com/HeritageWare/heritage-lotus123) |

Coordinate shared storage changes through the [xBase record boundary](adr/0002-xbase-record-boundary.md) before updating consumers. Require bidirectional reference round-trips for writable format packets.
