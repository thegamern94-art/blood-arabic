# blood-arabic

Pure-Blood, zero-FFI, `caps: []` Arabic & RTL utilities for the [Blood](https://blood-lang.org/) programming language — plus a tested Windows DirectWrite BiDi/RTL patch for `anomalyco/blood#2076`.

**MIT Licensed** · Author: **Idriss Zaghez** ([@thegamern94-art](https://github.com/thegamern94-art))

## Install

```sh
blood pkg add github:thegamern94-art/blood-arabic@v0.1.0
```

## Modules (`namespace blood_arabic`)

- **`normalize.blood`** — Search & OCR normalization battle-tested against **51,150** real Algerian legal articles:
  - Strips tashkeel/harakat (`U+064B..U+065F`, `U+0670`), tatweel (`U+0640`), BOM, and BiDi format controls
  - Folds Arabic Presentation Forms-B (`U+FE80..U+FEF4`) & Lam-Alef ligatures (`U+FEF5..U+FEFC`)
  - Folds alef/hamza (`آ أ إ ٱ -> ا`), alef maqsura / Persian yeh (`ى ی -> ي`), ta marbuta / Urdu heh (`ة ھ -> ه`), Persian kaf (`ک -> ك`)
  - Converts Arabic-Indic (`٠-٩`) & Extended Arabic-Indic (`۰-۹`) digits to ASCII `0-9`
- **`bidi.blood`** — UAX #9 helpers:
  - `detect_dir(text)` — Paragraph base direction (P2/P3)
  - `is_strong_rtl`, `is_strong_ltr`, `is_bidi_control`, `mirror_bracket`
  - `wrap_lines_logical(text, max_chars)` — Wrap *before* visual reordering so RTL lines never wrap bottom-to-top
- **`fts.blood`** — Safe FTS5 query sanitizer/builder for `bsqlite` + `fts5/`:
  - `fts5_query(raw, prefix)`

## Running Tests

```sh
blood test
```

## Windows DirectWrite BiDi/RTL Patch (`#2076`)

See [`patches/win-dwrite-bidi.patch`](patches/win-dwrite-bidi.patch) — fixes `pkg/ui/win/dwrite_c.h` and `pkg/ui/win/text_win.c` to enable:
- `IDWriteTextAnalyzer::AnalyzeBidi` (vtable slot 4)
- Paragraph base direction detection (P2/P3)
- Per-run `is_rtl` shaping (`GetGlyphs` / `GetGlyphPlacements`)
- Odd-level glyph span reversal + `dx` flip for Blood's LTR glyph emitter
- UAX #9 L2 visual run reordering
- RTL-aware single-line ellipsis truncation (`…` on visual left, keeping sentence start on visual right)

### Visual Proof

| Before (`v0.0.23` unpatched) | After (patched) |
| --- | --- |
| ![before](assets/before.png) | ![after](assets/after.png) |

12-case torture suite (all 4 Lam-Alef ligatures, nested brackets & guillemets, dates/currency/percent, Arabic-Indic + Western digits, 3-level AR/FR/AR/FR BiDi, heavy harakat + Bismillah, Urdu Heh `U+06BE`, explicit RLM/LRM, Arabic punctuation, centered title, and overflowing RTL ellipsis):

![torture suite](assets/torture_fixed.png)
