# blood-arabic

Pure-Blood, zero-FFI, `caps: []` Arabic & RTL utilities for the [Blood](https://blood-lang.org/) programming language — plus a tested Windows DirectWrite BiDi/RTL patch for `anomalyco/blood#2076`.

**MIT Licensed** · Author: **Idriss Zaghez** ([@thegamern94-art](https://github.com/thegamern94-art))

## Install (drop-in Blood package)

```sh
blood pkg add github:thegamern94-art/blood-arabic@v0.1.0
```

Or add directly in `package.blood`:

```blood
deps: [
    Dep {
        name: "blood_arabic"
        source: .Git { url: "https://github.com/thegamern94-art/blood-arabic.git", tag: "v0.1.0" }
        caps: []
    }
]
```

## Quick Example

```blood
let clean: str = blood_arabic.normalize_arabic("شھرين من الْعَمَلِ ١٢") // -> "شهرين من العمل 12"
let dir: blood_arabic.Dir = blood_arabic.detect_dir("المادة 79")       // -> Dir.Rtl
let lines = blood_arabic.wrap_lines_logical(article, 64)               // wrap BEFORE BiDi reorder
let q: str = blood_arabic.fts5_query("القَانُونُ، (08-09)؟", true)       // -> "\"القانون\"* \"08-09\"*"
```

## Modules (`namespace blood_arabic`)

- **`normalize.blood`** — Search & OCR normalization verified against **51,150** real Algerian legal articles:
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

## Real-World Benchmark (51,150 Articles, `--release`)

Measured on Windows 11 x86-64 with Blood `v0.0.23` + `bsqlite` over `all-public.sqlite` (193 MB DB, 51,150 legal articles, 31.1 MB UTF-8):

| Operation | Scope | Time | Throughput |
| --- | --- | ---: | ---: |
| `bsqlite` DB open | 193 MB SQLite | 2 ms | — |
| Load all rows | 51,150 articles | 154 ms | ~332k rows/s |
| `normalize_arabic` | 51,150 articles (32.64 MB) | 184 ms | **~278k articles/s (~177 MB/s)** |
| `detect_dir` | 51,150 articles | 6 ms | **~8.5M articles/s** |
| `wrap_lines_logical` | 10,000 articles → 92,064 lines | 38 ms | **~2.4M lines/s** |
| `fts5_query` | 5,000 full articles (3.27 MB) | 40 ms | **~125k docs/s** |

- Articles modified by normalization: **32,516 / 51,150 (63.6%)**
- Invalid UTF-8 outputs: **0**
- Detected direction: **33,148 RTL** · **18,002 LTR**

## Running Tests

```sh
blood test
```

## Windows DirectWrite BiDi/RTL Patch (`anomalyco/blood#2076`)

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

## For AI Coding Agents

See [`llms.txt`](llms.txt) and [`AGENTS.md`](AGENTS.md) for concise API signatures, install commands, and Windows patch instructions.
