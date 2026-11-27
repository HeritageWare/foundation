# Roadmap

Phase 0 is complete. The public organization, nine repositories, and verified HTTPS website are live. [Phase 0 milestone](https://github.com/HeritageWare/foundation/milestone/1) · [Website](https://heritageware.dev/)

The initial implementations have runnable development slices. Visual FoxPro includes the PRG interpreter, read-only DBF and SQL, and a project and form workspace. dBASE III reads fixed-width DOS tables, Clipper starts with a small source interpreter, and Lotus starts with an independent worksheet reader. See the product READMEs for commands, scope, and evidence.

| Phase | Scope | Completion evidence |
| --- | --- | --- |
| 0. Foundation setup | Audit the organization, confirm licensing, establish governance, prepare profile and website, and inventory repositories. | Published repositories and verified settings, or listed owner actions for domain setup. |
| 1. Research and conformance | Identify exact reference builds and usage rights, document independent implementation, design conformance, and establish CI. | Private versioned reference manifests, accepted ADRs, synthetic cases, and platform-specific CI results. |
| 2. First Visual FoxPro vertical slice | Run a small PRG subset and inspect a synthetic VFP DBF with a read-only native CLI. | Reproducible results, documented errors and semantics, and evidence-backed compatibility rows. |
| 3. Data engine and object model | Expand VFP SQL, work areas, data semantics, and object model. Begin Lotus format research and dBASE III vertical slice as capacity permits. | Reference-backed behavior and format tests, including corruption and round-trip checks before enabling writes. |
| 4. Forms and other historical profiles | Run an independently authored VFP form and develop Lotus, dBASE II, and Clipper slices as capacity permits. | Reproducible form events and data binding, representative original-style workflows, and cross-platform tests. |

The release target is Visual FoxPro 9.0 SP2. Record the exact build and patches before reporting reference-verified results. Confirm the exact dBASE II and III platforms and builds, the provisional Clipper target, and the Lotus release through Phase 1 research. Releases require founder approval.

## Product development sequence

Each product can advance in its own checkout. Coordinate shared storage changes through the core before updating consumers. Keep private research inputs and traces outside public Git. The public suite uses independently authored or explicitly redistributable inputs.

| Track | Current development slice | Next increments in order |
| --- | --- | --- |
| [Visual FoxPro](https://github.com/HeritageWare/heritage-foxpro) | VFP PRG, DBF, SQL, and project and form workflow | Establish regression coverage for project startup and scoped work areas, extend original-form execution, then validate data writes and editing workflows. |
| [dBASE](https://github.com/HeritageWare/heritage-dbase) | dBASE III DOS non-memo DBF inspection and rows | Confirm an exact dBASE III reference and record behavior, add a bounded command and work-area slice, then profile DBT, indexes, and writes. Research dBASE II DOS and CP/M as separate profiles. |
| [Clipper](https://github.com/HeritageWare/heritage-clipper) | Standalone source interpreter with a provisional CA-Clipper 5.2e target | Confirm the target against a lawful original, extend expression and procedure semantics, then introduce DBF access through a tested RDD profile. Track earlier Clipper releases separately. |
| [Lotus 1-2-3](https://github.com/HeritageWare/heritage-lotus123) | Read-only worksheet records | Confirm the release and fixture evidence, extend cell and format coverage, then add formulas and keyboard workflows. |
| [Compatibility suite](https://github.com/HeritageWare/compatibility-suite) | Conformance policy and repository scaffold | Standardize case metadata and result normalization, then connect each product's synthetic smoke tests. Publish only evidence-backed results. |

See the [shared storage decision](adr/0002-xbase-record-boundary.md) for the initial dependency boundary.
