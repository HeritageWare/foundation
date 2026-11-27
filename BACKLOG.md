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

Proposed milestone names follow the roadmap phases. Use the first four rows plus private security intake for Phase 0; the remaining rows seed Phase 1. Create issues after their target repositories exist. Apply `good first issue` once a bounded task has all prerequisites and review support.
