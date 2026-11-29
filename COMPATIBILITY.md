# Compatibility and evidence policy

Measure source, observable behavior, file layout and byte fidelity, terminal and GUI interaction, errors, and interoperability. Strict modes preserve observed quirks. Modern extensions are opt-in. Track execution of original binaries as a separate scope. Keep unknown behavior untested and visible.

Apply the [engineering and fidelity gates](adr/0003-engineering-and-fidelity-gates.md) to every product. Measure DOS interactive behavior through the [shared DOS console boundary](adr/0004-shared-dos-console-boundary.md). Identify opt-in features absent from the target as **Heritage Extensions**.

Record the exact reference build, patches, platform, locale, code page, configuration, and artifact digests in the reference manifest for each reproducible observation. Restrict access to acquisition details and exact environment records. For public claims, identify the product target, the test conditions relevant to the behavior, and the evidence class. Use published interfaces, legally accessible behavioral observations, independently authored specifications, and synthetic inputs. Qualify `partial` and `implemented` claims with the applicable `evidence_class` and supporting cases in the [conformance plan](CONFORMANCE.md).

Keep vendor source, binaries, ROMs, manuals, screenshots, and datasets outside public repositories unless their redistribution rights are documented. Never bypass license controls. Each public fixture needs provenance and rights metadata. Review component licenses and product name use before reuse or publication. Document contested cases and seek jurisdiction-specific advice before proceeding.

Separate observation/specification work from implementation where staffing and evidence allow. Disclose limitations, including uncertain AI training provenance, when strict clean-room separation cannot be established. Document unknowns and avoid legal certification claims.
