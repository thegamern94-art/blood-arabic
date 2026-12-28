<div align="center">

# blood-arabic

[![BloodPkg](https://bloodpkg.org/badge/thegamern94-art/blood-arabic.svg)](https://bloodpkg.org/pkg/thegamern94-art/blood-arabic/)

**Pure-Blood, zero-FFI Arabic & RTL utilities for the [Blood](https://blood-lang.org/) programming language**  
plus a tested Windows DirectWrite BiDi/RTL patch for [`anomalyco/blood#2076`](https://github.com/anomalyco/blood/issues/2076)

[![Release](https://img.shields.io/github/v/release/thegamern94-art/blood-arabic?color=18342a)](https://github.com/thegamern94-art/blood-arabic/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Blood](https://img.shields.io/badge/blood-v0.0.23-red.svg)](https://github.com/anomalyco/blood)
[![Capabilities](https://img.shields.io/badge/caps-%5B%5D%20zero--FFI-success.svg)](#api)

[Install](#install) · [Quick Start](#quick-start) · [API](#api) · [Benchmarks](#benchmarks) · [Windows RTL Patch](#windows-directwrite-rtl-patch) · [AI Agents](#for-ai-coding-agents)

</div>

---

## Why `blood-arabic`?

- **Zero FFI, zero `unsafe`, `caps: []`** — works on Windows, macOS, Linux, and WebAssembly.
- **Battle-tested on real data** — verified against **51,150** Algerian legal articles (31.1 MB UTF-8) with **0 invalid UTF-8** outputs.
- **Fast** — normalizes **~278,000 articles/s (~177 MB/s)** and detects base direction at **~8.5M articles/s**.
- **Fixes real OCR & BiDi bugs** — handles Presentation Forms-B, Urdu Heh (`U+06BE`), Arabic-Indic digits, tashkeel, bracket mirroring, and wrap-before-reorder.

## Install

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

## Quick Start

```blood
// 1. Normalize Arabic text & OCR quirks for high-recall search
let clean: str = blood_arabic.normalize_arabic("شھرين من الْعَمَلِ ١٢")
// -> "شهرين من العمل 12"

// 2. Detect paragraph base direction (UAX #9 P2/P3)
let dir: blood_arabic.Dir = blood_arabic.detect_dir("المادة 79")
// -> Dir.Rtl

// 3. Wrap in logical order BEFORE BiDi reordering (avoids bottom-to-top wrapping)
let lines = blood_arabic.wrap_lines_logical(article, 64)

// 4. Build safe FTS5 MATCH queries for bsqlite
let q: str = blood_arabic.fts5_query("القَانُونُ، (08-09)؟", true)
// -> "\"القانون\"* \"08-09\"*"
```

## API

All exports live under `namespace blood_arabic`:

| Module | Function / Type | Description |
| --- | --- | --- |
| `normalize.blood` | `normalize_arabic(input: str) -> str` | Strips tashkeel/harakat (`U+064B..U+065F`, `U+0670`), tatweel (`U+0640`), BOM, and BiDi format controls; folds Presentation Forms-B (`U+FE80..U+FEF4`), Lam-Alef ligatures (`U+FEF5..U+FEFC`), alef/hamza (`آ أ إ ٱ -> ا`), `ى ی -> ي`, `ة ھ -> ه`, `ک -> ك`, and Arabic-Indic / Extended digits (`٠-٩`, `۰-۹`) to ASCII `0-9`. |
| `normalize.blood` | `normalize_digits(input: str) -> str` | Converts Arabic-Indic & Extended Arabic-Indic digits to ASCII `0-9`. |
| `normalize.blood` | `fold_presentation_form_b(cp: u32) -> u32` | Maps single Presentation Form-B scalars back to standard Arabic. |
| `normalize.blood` | `push_utf8(mut out: Vec<u8>, cp: u32)` | Encodes a Unicode scalar as UTF-8 bytes into `out`. |
| `bidi.blood` | `enum Dir { Ltr, Rtl }` | Paragraph base direction (`@derive(Copy, Eq, Show)`). |
| `bidi.blood` | `detect_dir(text: str) -> Dir` | First-strong directional scalar detection (UAX #9 P2/P3). |
| `bidi.blood` | `wrap_lines_logical(text: str, max_chars: u64) -> Vec<str>` | Wraps logical UTF-8 text before visual BiDi reordering. |
| `bidi.blood` | `mirror_bracket(cp: u32) -> u32` | Mirrors paired delimiters (`()`, `<>`, `[]`, `{}`, `«»`). |
| `bidi.blood` | `is_strong_rtl` / `is_strong_ltr` / `is_bidi_control` | Character classification helpers (`u32 -> bool`). |
| `fts.blood` | `fts5_query(raw: str, prefix: bool) -> str` | Normalizes Arabic input, strips FTS5 operators, and quotes tokens for `bsqlite` + `fts5/`. |

## Benchmarks

Measured with `--release` on Windows 11 x86-64 using Blood `v0.0.23` + `bsqlite` over `all-public.sqlite` (193 MB DB, **51,150** Algerian legal articles, 31.1 MB UTF-8):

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

## Windows DirectWrite RTL Patch

Blood `v0.0.23`'s Windows text host (`pkg/ui/win/text_win.c`) shapes LTR-only ([`anomalyco/blood#2076`](https://github.com/anomalyco/blood/issues/2076)).  
[`patches/win-dwrite-bidi.patch`](patches/win-dwrite-bidi.patch) enables native DirectWrite BiDi/RTL shaping with zero external DLLs:

- Enables `IDWriteTextAnalyzer::AnalyzeBidi` (vtable slot 4 in `dwrite_c.h`)
- Adds UAX #9 P2/P3 paragraph base-direction detection and real `sink_set_bidi`
- Passes `is_rtl` to `GetGlyphs` & `GetGlyphPlacements`, flips odd-level spans for Blood's LTR glyph emitter, and applies UAX #9 L2 visual run reordering
- Fixes RTL single-line overflow truncation in `emit_line` (`…` on visual left, keeping sentence start on visual right)

### Visual Proof

| Before (`v0.0.23` unpatched) | After (patched) |
| :---: | :---: |
| ![Before patch](assets/before.png) | ![After patch](assets/after.png) |

<details>
<summary><strong>12-case torture suite</strong> (Lam-Alef ligatures, nested brackets, dates/currency, Arabic-Indic digits, 3-level BiDi, harakat, Urdu Heh, RLM/LRM, punctuation, RTL ellipsis)</summary>

![Torture suite](assets/torture_fixed.png)

</details>

> **Known scope limits of the patch:** multi-line logical wrapping inside `emit_wrapped` and interactive caret/selection mapping are not covered yet.

## Development

```sh
blood check && blood lint && blood test
```

## Project Layout

```text
package.blood                  # Blood manifest (caps: [])
src/
  normalize.blood              # Arabic & OCR normalization
  bidi.blood                   # UAX #9 helpers & logical wrapper
  fts.blood                    # FTS5 query builder for bsqlite
  arabic_tests.blood           # Unit tests
patches/
  win-dwrite-bidi.patch        # DirectWrite BiDi/RTL patch for #2076
assets/
  before.png / after.png       # Visual proof
  torture_fixed.png            # 12-case torture suite output
llms.txt / AGENTS.md           # Machine-readable guides for AI agents
```

## For AI Coding Agents

- [`llms.txt`](llms.txt) — concise API & patch index
- [`AGENTS.md`](AGENTS.md) — drop-in usage instructions for coding agents

## License

[MIT](LICENSE) © 2026 **Idriss Zaghez** ([@thegamern94-art](https://github.com/thegamern94-art))
