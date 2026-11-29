# ADR 0004: Share a DOS virtual console across products

Status: Proposed.

Use `heritage-dos-console` as the shared 80×25 virtual console for the DOS profiles of dBASE II and III, CA-Clipper 5.2e, and Lotus 1-2-3 Release 2.x. Keep the crate independent of `xbase-core` and the product engines. Each product owns its prompts, menus, keybindings, command semantics, and runtime state.

The console owns a fixed 80-column, 25-row buffer. Each cell stores a glyph byte and a CGA/VGA attribute byte with 16-color support. Provide CP437 and CP850 tables for converting glyph bytes at display and input boundaries. Preserve the original bytes in the buffer. Provide cursor positioning and save and restore operations, region save and restore operations, scrolling within a region, and structured keyboard events carrying key identity and modifiers.

Use `crossterm` for the real terminal backend. Use an RAII guard to restore terminal state and cursor visibility on normal exit, error return, and unwinding. Provide a deterministic headless backend that accepts scripted keyboard events and exposes cell and cursor snapshots for the same console and product runtime. The `compatibility-suite` v2 session runner uses that backend to replay 80×25 interactions and compare expected screen state. See the [conformance and CI plan](../CONFORMANCE.md).

Use a sibling path dependency for local development until the dedicated `HeritageWare/heritage-dos-console` repository is published. Then pin a reviewed Git commit in each consumer and include its Cargo lockfile. Verify product workflows and shared console behavior before advancing the pin.
