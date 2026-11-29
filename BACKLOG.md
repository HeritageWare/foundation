# Initial issue backlog

| Issue | Acceptance criteria | Depends on | Labels |
| --- | --- | --- | --- |
| Confirm public repository and licensing plan | Record owner decisions on repositories, original code, original documentation, and DCO. | Organization audit | priority:P0 |
| Publish Foundation governance | Charter, governance, support and conduct routes accessible from public profile. | Licensing and visibility | priority:P0 |
| Publish Pages staging site | All nine pages load at the project path and link checks pass. | Public website repository | priority:P0 |
| Verify custom domain and HTTPS | Owner confirms verification TXT, DNS preserves mail records, and apex plus www serve or redirect over HTTPS. | Pages staging | blocked |
| Establish private security intake | Verify private reporting on published repositories and update the shared policy. | Public repositories | security |
| Establish Visual FoxPro reference testing | Document the behavior to observe and the evidence needed for a reproducible result. | Reference environment | research, dialect:foxpro, priority:P0 |
| Document VFP DBF profile | Review bounded parsing, code pages, deletion flags, malformed inputs, and synthetic fixture rights. | VFP reference environment | format:dbf, dialect:foxpro |
| Design conformance case schema | Validate a synthetic case with evidence class, assertions, and artifact rights. | Evidence policy | compatibility |
| Configure Rust CI | Record independent compile and execution results on the initial four-platform matrix. | Code-bearing workspace | compatibility |
| Distinguish dBASE II and III profiles | Select lawful reference builds, record platforms, and identify format differences. | Reference access | research, dialect:dbase2, dialect:dbase3 |
| Compare Harbour and xHarbour | Publish an ADR comparing behavior, component licenses, and independence constraints. | Candidate Clipper references | research, dialect:clipper |
| Select Lotus DOS profile | Tie an exact lawful reference build to an initial workbook format and keyboard workflow. | Reference access | research, product:lotus123 |

The first four rows and security intake cover Phase 0. The remaining rows seed Phase 1.

## P0–P3 delivery backlog

Use the [roadmap](ROADMAP.md) and the [engineering and fidelity gates](adr/0003-engineering-and-fidelity-gates.md) to scope delivery packets. Use the [shared DOS console boundary](adr/0004-shared-dos-console-boundary.md) for the P3 console and session runner.

| Issue | Acceptance criteria | Depends on | Labels |
| --- | --- | --- | --- |
| Launch Visual FoxPro into its historical workspace | `_SCREEN` opens with a working `Command` window. A command executes through the production runtime. Native checks cover the layout and keybindings in scope. | VFP reference profile | dialect:foxpro, priority:P0 |
| Wire Visual FoxPro project and form controls | Project and form windows match the target anatomy and dispatch supported actions through the runtime. | Historical workspace | dialect:foxpro, priority:P0 |
| Enforce evidence and status consistency | Migrate existing cases to explicit evidence classes. CI validates classes and case references and rejects conflicting claims and roadmap status. | Versioned case schema | compatibility, priority:P0 |
| Unify Visual FoxPro runtime and `DataSession` | The `Command` window, PRG, project startup, and forms share runtime execution and active data-session semantics. Cases cover work areas, SQL, navigation, and errors. | Historical workspace and wired controls | dialect:foxpro, priority:P1 |
| Provide Heritage Native Build | An explicit opt-in builds and launches a standalone Visual FoxPro application on the native CI matrix without Windows or .NET build dependencies. Strict mode stays the default. | Unified runtime and native CI | dialect:foxpro, priority:P2 |
| Implement `heritage-dos-console` | The shared 80×25 buffer, encodings, cursor and region operations, keyboard events, and terminal and headless backends satisfy ADR 0004. | Shared DOS console boundary | compatibility, priority:P3 |
| Add v2 interactive conformance | The suite replays structured keys through the headless backend and checks cell bytes, attributes, cursor, and session exit at the required steps. | Shared DOS console and case schema | compatibility, priority:P3 |
| Launch dBASE at the dot prompt | DOS dBASE II and III each start at `.` and pass a profile-specific command and exit session. | Shared DOS console and v2 suite | dialect:dbase2, dialect:dbase3, priority:P3 |
| Run Clipper in an interactive DOS console | An interpreted Clipper program passes an 80×25 keyboard, display, and exit session. | Shared DOS console and v2 suite | dialect:clipper, priority:P3 |
| Launch the Lotus grid and command menu | The 80×25 grid passes cell navigation, `/` menu command, and exit assertions. | Shared DOS console and v2 suite | product:lotus123, priority:P3 |

Create issues after their target repositories exist. Apply `good first issue` once a bounded task has all prerequisites and review support.
