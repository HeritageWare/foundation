# Conformance and CI plan

A versioned public case manifest identifies the case, product target, test conditions relevant to the behavior, `evidence_class`, and public fixture provenance and license. Batch cases record invocation, independently authored or licensed inputs, expected stdout, stderr, exit status, and file effects. Link observations internally to a reference manifest with the exact build, patches, environment configuration, acquisition provenance, and reference artifact digests. Assert exact bytes where material and name any permitted normalization for paths or timestamps. Keep expected results independently authored. Public fixtures must be synthetic or covered by verified redistribution rights.

Keep reference runners private unless their redistribution and automation rights permit public use. Run public cases on HeritageWare implementations. Emit machine-readable JSON and a Markdown report with pass, fail, skip, and untested counts, denominators, evidence class, and coverage gaps. A skipped case never counts as passed. Track parser, runtime, storage, terminal, locking, interoperability, GUI, spreadsheet calculation, and macro cases separately.

## Evidence classes

Every conformance case across the repositories must declare exactly one `evidence_class` under the [engineering and fidelity gates](adr/0003-engineering-and-fidelity-gates.md).

| `evidence_class` | Required basis |
| --- | --- |
| `implemented-unverified` | Synthetic self-tests with expectations based on the implementation. These cases support regression checks and are ineligible to close roadmap packets. |
| `spec-backed` | Expected results derived from cited published documentation, with applicable errors and edge cases covered. |
| `reference-verified` | Recorded comparison with a licensed reference build under the stated conditions. For writable formats, verify that each implementation can read what the other wrote and check resulting data and material bytes against the profile. |

Keep a claim within the scope of its passing cases. Use separate cases when assertions have different evidence classes. Apply any stronger evidence requirement stated in the roadmap packet.

## Version 2 interactive session manifests

The `compatibility-suite` v2 manifest must support interactive 80×25 DOS session cases alongside batch cases. An interactive case declares the product and profile, launch arguments and starting fixtures, CP437 or CP850 code page, and an ordered sequence of structured key events and assertions. Assert the initial screen and the relevant screen state after input. Screen assertions identify cells or regions by column and row and record expected glyph bytes and attributes where material. Record expected cursor position and visibility where relevant, and include exit status and file effects when the workflow covers them.

Replay events through the product's historical entry point with the deterministic headless backend from the [shared DOS console boundary](adr/0004-shared-dos-console-boundary.md). Use named checkpoints tied to session steps so replays depend on event order and state. Cover launch, keyboard dispatch, screen updates, and exit through the production console and runtime. Record real terminal and native GUI checks separately from headless sessions.

## Cross-file consistency checks

Require CI to validate the manifest version, case IDs, allowed evidence classes, and the supporting metadata for each class. Resolve the case IDs cited by public compatibility claims and roadmap packets. Reject unqualified claims, missing case references, mismatched target profiles or tiers, and claims that exceed the scope of their cases. Require passing cases for every required behavior before accepting a packet as closed. Each required behavior needs `spec-backed` or `reference-verified` evidence at the tier specified by the packet. Apply the checks across product documentation, suite manifests and results, and roadmap status.

## Native CI

Start with native Linux x86-64 (`ubuntu-24.04`), Linux ARM64 (`ubuntu-24.04-arm`), macOS ARM64 (`macos-15`), and Windows x86-64 (`windows-2025`). The GitHub runner catalog lists candidate labels. Confirm effective availability with jobs. Add Intel macOS and Windows ARM64 after verifying runner and toolchain constraints. Record compile-only and native test results separately.

Code CI runs `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets --locked -- -D warnings`, and `cargo test --workspace --locked` with the repository pin. Add property tests, dependency and license checks, and bounded fuzzing as parsers land. Pin actions by full SHA, set minimal job permissions, avoid secrets in pull request code, and use Dependabot for update proposals. Protect main against deletion and force pushes, and require stable CI checks after their first successful runs. Keep the founder able to merge without a second reviewer during solo maintenance.
