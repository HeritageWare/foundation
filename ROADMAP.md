# Roadmap

Phase 0 is complete. The public organization, nine repositories, and verified HTTPS website are live. [Phase 0 milestone](https://github.com/HeritageWare/foundation/milestone/1) · [Website](https://heritageware.dev/)

The published development slices provide runnable CLIs for all four products. Visual FoxPro also includes a project and form workspace. The compatibility suite runs synthetic smoke cases against the product CLIs and reports evaluated cases and known gaps.

| Phase | Scope | Completion evidence |
| --- | --- | --- |
| 0. Foundation setup | Audit the organization, confirm licensing, establish governance, prepare profile and website, and inventory repositories. | Published repositories and verified settings, or listed owner actions for domain setup. |
| 1. Research and conformance | Identify exact reference builds and usage rights, document independent implementation, design conformance, and establish CI. | Private versioned reference manifests, accepted ADRs, synthetic cases, and platform-specific CI results. |
| 2. First Visual FoxPro vertical slice | Run a small PRG subset and inspect a synthetic VFP DBF with a read-only native CLI. | Reproducible results, documented errors and semantics, and evidence-backed compatibility rows. |
| 3. Data engine and object model | Expand VFP SQL, work areas, data semantics, and object model. Begin Lotus format research and dBASE III vertical slice as capacity permits. | Reference-backed behavior and format tests, including corruption and round-trip checks before enabling writes. |
| 4. Forms and other historical profiles | Run an independently authored VFP form and develop Lotus, dBASE II, and Clipper slices as capacity permits. | Reproducible form events and data binding, representative original-style workflows, and cross-platform tests. |

The release target is Visual FoxPro 9.0 SP2. The initial targets for the other work are DOS dBASE III, CA-Clipper 5.2e DOS, and the DOS Lotus 1-2-3 Release 2.x WK1 profile. Record the exact builds and patches in the private inventory before assigning reference evidence to a case. Releases require founder approval.

## Product development sequence

Each product can advance in its own checkout. Coordinate shared storage changes through the core before updating consumers. Keep private research inputs and traces outside public Git. The initial conformance manifest records implementation-only evidence for its synthetic CLI cases. Local reference observations support only their recorded test conditions.

| Track | Current development slice | Next increments in order |
| --- | --- | --- |
| Visual FoxPro | VFP PRG, DBF, SQL, project and form workflow, and signed navigation in one read-only work area. | Expand regression coverage for project startup and form saves, align cursor behavior across PRG and forms, and validate broader editing workflows. [Product](https://github.com/HeritageWare/heritage-foxpro) |
| dBASE | DOS dBASE III non-memo DBF inspection, physical records, and read-only navigation with cursor flags. | Expand observed cursor cases, then profile DBT, indexes, and writes. Research dBASE II DOS and CP/M as separate profiles. [Product](https://github.com/HeritageWare/heritage-dbase) |
| Clipper | Standalone source interpreter with same-file procedures, positional arguments, and scalar functions. | Expand verified source behavior and introduce DBF access through a tested RDD profile. Track earlier Clipper releases separately. [Product](https://github.com/HeritageWare/heritage-clipper) |
| Lotus 1-2-3 | Read-only WK1 integer, numeric, label, and formula records with cached numeric results and error labels. | Investigate cached text results and token interpretation before adding formula evaluation and historical keyboard workflows. [Product](https://github.com/HeritageWare/heritage-lotus123) |
| Compatibility suite | Versioned JSON case manifest and local JSON and Markdown reports covering synthetic smoke cases for the four product CLIs. | Expand the case set and connect it to native CI. Record scope gaps and evidence classes for the cases reported. [Repository](https://github.com/HeritageWare/compatibility-suite) |

See the [shared storage decision](adr/0002-xbase-record-boundary.md) for the initial dependency boundary.
