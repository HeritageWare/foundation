# ADR 0002: Share physical record storage across xBase readers

Status: Accepted for the initial implementation slices.

The first shared Rust primitive validates an exact fixed-width record area and borrows each physical record in order. Visual FoxPro and the DOS dBASE III reader use it after their own header, descriptor, and footer validation. The primitive preserves the raw record, including the status byte. Dialect readers own field interpretation, deletion and visibility rules, work areas, memo and index semantics, and locking.

Keep independent Cargo projects. Consumers pin the same public Git revision of `xbase-core` and include their lockfiles. Publish a reviewed core commit before updating consumer pins. Validate core invariants and dialect-level tests in both readers before landing a shared behavior change. Add another consumer when it has an evidenced format profile. Lotus has an independent spreadsheet engine.

Inside the FoxPro project, format parsers, language and runtime modules, and application services form separate module boundaries. CLI and HTTP adapters use typed application or form operations. The front-end assets and macOS shell are platform interfaces. Split crates when an additional consumer or release boundary requires a separately maintained API.
