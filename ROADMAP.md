# Roadmap

Phase 0 is complete. The public organization, nine repositories, and verified HTTPS website are live. [Phase 0 milestone](https://github.com/HeritageWare/foundation/milestone/1) · [Website](https://heritageware.dev/)

Phase 2 is in progress. The initial Visual FoxPro workspace includes a native PRG interpreter, a read-only DBF CLI and an interface for one preopened table. The first checks exercise independently authored inputs. Hosted CI and reference coverage for the release target are pending.

| Phase | Scope | Completion evidence |
| --- | --- | --- |
| 0. Foundation setup | Audit the organization, confirm licensing, establish governance, prepare profile and website, and inventory repositories. | Published repositories and verified settings, or listed owner actions for domain setup. |
| 1. Research and conformance | Identify exact reference builds and usage rights, document independent implementation, design conformance, and establish CI. | Private versioned reference manifests, accepted ADRs, synthetic cases, and platform-specific CI results. |
| 2. First Visual FoxPro vertical slice | Run a small PRG subset and inspect a synthetic VFP DBF with a read-only native CLI. | Reproducible results, documented errors and semantics, and evidence-backed compatibility rows. |
| 3. Data engine and object model | Expand VFP SQL, work areas, data semantics, and object model. Begin Lotus format research and dBASE III vertical slice as capacity permits. | Reference-backed behavior and format tests, including corruption and round-trip checks before enabling writes. |
| 4. Forms and other historical profiles | Run an independently authored VFP form and develop Lotus, dBASE II, and Clipper slices as capacity permits. | Reproducible form events and data binding, representative original-style workflows, and cross-platform tests. |

The release target is Visual FoxPro 9.0 SP2. Record the exact build and patches before reporting reference-verified results. Select the dBASE II platform, dBASE III release, Clipper release, and Lotus release through Phase 1 research. Releases require founder approval.
