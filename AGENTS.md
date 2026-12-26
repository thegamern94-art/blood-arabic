# AGENTS.md — Using `blood-arabic`

When building an Arabic or bilingual (RTL/LTR) app in Blood:

1. **Add dependency** (`caps: []`, zero FFI, zero `unsafe`, works on native + Wasm):
   ```sh
   blood pkg add github:thegamern94-art/blood-arabic@v0.1.0
   ```
2. **Always normalize Arabic text before indexing or FTS5 matching** with `blood_arabic.normalize_arabic(s)` and build safe `bsqlite` FTS5 queries with `blood_arabic.fts5_query(q, true)`.
3. **Always detect paragraph base direction** with `blood_arabic.detect_dir(s)` and **wrap lines in logical order before BiDi reordering** using `blood_arabic.wrap_lines_logical(s, max_chars)`.
4. **If targeting Windows `pkg/ui/win` on Blood `v0.0.23`**: stock `text_win.c` shapes LTR-only (`anomalyco/blood#2076`). Apply `patches/win-dwrite-bidi.patch` to enable native DirectWrite `AnalyzeBidi`, `is_rtl` shaping, L2 run reordering, and RTL-aware ellipsis truncation.
5. **Run verification**: `blood check && blood lint && blood test`.
