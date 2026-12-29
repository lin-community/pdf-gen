# pdf-gen

English | [简体中文](README.zh-CN.md)

Pure-Lin **write-only** PDF 1.4 document generator built on [`font`](https://github.com/lin-community/font) (`>= 0.1.2`) and [`gzip`](https://github.com/lin-community/gzip) (`>= 0.3.0`).

> **Scope:** Generates PDF 1.4 files only. Does **not** parse, edit, fill forms, encrypt/sign, or rasterize existing PDFs — for PDF parsing, inspection, and text/object extraction, use [`lin-community/pdf`](https://github.com/lin-community/pdf).

## Features

- **Flat object & header arena with exact `xref` serializer**: Deterministic 1-based object pool (`List[PdfObj]`) backed by a single flat `headerArena`, zero-alloc `AppendI64`/`AppendPdfNum`/`AppendXrefOffset`, bulk-slice `AppendEscapedPdfString`, and atomic-on-error `RenderInto(var out: List[U8])`.
- **FlateDecode compression**: Content streams, embedded font streams, ToUnicode CMaps, and Image XObjects compressed via `gzip.ZlibCompress` (can be toggled with `SetCompression(false)`).
- **Standard-14 WinAnsi fonts**: `Helvetica`, `Helvetica-Bold`, `Times-Roman`, and `Courier` with strict escaping and rejection of non-ASCII / control bytes (raw UTF-8 is **never** dumped into WinAnsi).
- **TrueType CJK embedding (PDF 1.4 spec-compliant)**: Embeds TTF fonts as `/Subtype /Type0` + `/Encoding /Identity-H` + `/CIDFontType2` + `/FontDescriptor` (`/FontFile2` with `/Length1` and `FlateDecode`) + `/W` width array + `/ToUnicode` CMap (chunked into `<= 100` `beginbfchar` blocks) + 2-byte big-endian GID hex strings (`<004A...>`).
- **Auto-paginated tables**: `AddTable(size, TableSpec)` wraps ASCII and CJK cells in a single $O(N)$ pass using zero-copy slices and flat reusable row buffers, emits batched PDF 1.4 row path (`q ... re B/S Q`) and text (`BT ... ET`) operators, repeats headers across page breaks, and ships with a modern business default preset (`#F1F5F9` bold header, subtle `#F8FAFC` zebra rows, `#E2E8F0` borders, `1.45×` line height, per-column `TableAlign`, optional running header divider and `Page X / Y` footer).
- **Vector primitives & images**: `DrawLine`, `DrawRect` (fill/stroke/both), `DrawImageRgb` (`DeviceRGB`), and `DrawImageRgba` (`DeviceRGB` + `/SMask` `DeviceGray`).
- **Pre-allocation safety limits**: `PdfLimits` enforces `maxPages`, `maxObjects`, `maxImageDim`, and `maxFontBytes` before allocation, returning structured `PdfError`.
- **Portable core**: Filesystem persistence (`WriteToFile`) is isolated behind `@file:When(BuildTarget.HAS_FS)` using a same-directory temp file → `Sync()` → `Close()` → `Rename()`.

## Installation

Add `pdf-gen` to `lin.toml`:

```toml
[dependencies]
pdf_gen = { pkg = "lin-community/pdf-gen", version = "0.1.4" }
```

Requires Lin `>=0.21.0`.

## Quick Start

```lin
import pdf_gen

var doc = try pdf_gen.PdfDoc.New(pdf_gen.PdfLimits.Default())
doc.SetTitle("Quarterly Report")
doc.SetAuthor("pdf-gen")

// Optional: register a TrueType font for CJK / Unicode text (Type0 / Identity-H)
// try doc.AddFont("NotoSansSC", fontBytes)
// try doc.UseFont("NotoSansSC")

let page = try doc.AddPage(pdf_gen.PageSize.A4())
try doc.DrawText(page, 48.0, 760.0, "Hello PDF 1.4!", 18.0, pdf_gen.PdfColor.Black())
try doc.DrawLine(page, 48.0, 745.0, 547.0, 745.0, 1.0, pdf_gen.PdfColor.Gray(0.4))
try doc.DrawRect(page, 48.0, 680.0, 120.0, 48.0, true, true, 0.75, pdf_gen.PdfColor.Rgb(0.92, 0.95, 1.0), pdf_gen.PdfColor.Rgb(0.2, 0.4, 0.7))

// Auto-paginated table
try doc.AddTable(pdf_gen.PageSize.A4(), pdf_gen.TableSpec{
	headers: ["ID", "Name", "Amount"]
	rows: [
		["1", "Alpha", "100.00"],
		["2", "Beta", "250.50"]
	]
	repeatHeader: true
})

let bytes = try doc.Render()
try doc.WriteToFile("report.pdf")
```

## API Overview

| Type / Method | Description |
| :--- | :--- |
| `PdfErrorKind` | `InvalidConfig`, `InvalidCoord`, `LimitExceeded`, `FontError`, `Io` |
| `PdfLimits` | `maxPages` (2000), `maxObjects` (50000), `maxImageDim` (4096), `maxFontBytes` (16 MiB) |
| `PageSize` | `A4()`, `Letter()`, `Custom(wPt, hPt)` |
| `PdfColor` | `Rgb(r, g, b)`, `Black()`, `White()`, `Gray(v)` |
| `TableAlign` | `Left`, `Center`, `Right` per-column alignment |
| `TableSpec` | Headers, rows, optional `colWidths`, `colAligns`, font/size/margin/padding/colors, `lineHeightFactor` (default `1.45`), `zebraEnabled`/`zebraBgColor`, `headerTextColor`, `repeatHeader`, `headerText`, `footerText`, `showPageNumbers` |
| `PdfDoc.New(limits)` | Create a new document |
| `SetTitle` / `SetAuthor` / `SetCompression` | Metadata (UTF-16BE hex for non-ASCII) and `FlateDecode` toggle |
| `AddFont(name, fontBytes)` / `UseFont(name)` | Register TrueType font or switch active font |
| `AddPage(size) -> I32` / `PageCount() -> I64` | Append a page and inspect page count |
| `DrawText` / `DrawTextWithFont` | Render WinAnsi (Standard-14) or 2-byte GID hex (Type0) text |
| `DrawLine` / `DrawRect` | Basic stroked/filled vector primitives |
| `DrawImageRgb` / `DrawImageRgba` | Embed RGB24 or RGBA8 (with `/SMask`) Image XObjects |
| `AddTable(size, spec)` | Auto-paginated table layout |
| `Render() -> List[U8]` | Deterministic, idempotent PDF 1.4 serialization |
| `RenderInto(var out: List[U8])` | Serialize into a caller-reusable buffer (atomic on error) |
| `WriteToFile(path)` | Atomic-style write (`HAS_FS` only): temp file → `Sync()` → `Close()` → `Rename()` |

## Testing & Verification

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --opt speed --samples 5 --time 200ms
```

All tests run completely offline using a compact synthetic TrueType font (ASCII + CJK codepoints) generated in-memory — no external font downloads. The test suite includes a minimal PDF 1.4 validator checking `%PDF-1.4`, `startxref`/`%%EOF`, every 20-byte `xref` entry hitting exact `N 0 obj`, balanced `stream`/`endstream`, `/Length`, and zlib decompression of all `/FlateDecode` streams, plus a 50-page × 30-row × 6-column CJK+ASCII table stress test and a 4-worker `--race` test.

## Performance Baselines

Measured with [Lin](https://github.com/linlang-dev/lin) `0.22.0-rc.1` (`aarch64-macos`, `lin bench . --opt speed --samples 5 --time 200ms`):

| Benchmark | `0.1.3` Median | `0.1.4` Median | Speedup | `0.1.3` allocs/op | `0.1.4` allocs/op | `0.1.4` B/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchGen10PageText` | 915.0 us | 776.6 us | 1.18× | 775 | 419 | 1.1 MB |
| `BenchGen10PageTextInto` | - | 775.8 us | - | - | 417 | 1.1 MB |
| `BenchGen20PageTable` | 15.2 ms | 8.5 ms | 1.79× | 12,609 | 1,130 | 9.6 MB |
| `BenchFlateStream64KB` | 374.6 us | 373.7 us | 1.00× | 42 | 42 | 631.8 KB |
| `BenchEmbedImage` | 3.0 ms | 2.9 ms | 1.03× | 163 | 98 | 3.7 MB |

*Note:* `0.1.4` replaces per-cell `List[String]` / `String.FromBytes` wrapping with zero-copy slices in flat reusable row buffers, batches per-row table fills/borders and `BT ... ET` text operators, consolidates all indirect object dictionary headers into a single flat `headerArena` with zero-alloc `AppendI64`/`AppendXrefOffset`, and streams Type0 hex GIDs directly into page content buffers. Most remaining time and allocations in multi-page benchmarks are inside `gzip.ZlibCompress` (`~42` allocs/page).

## Known Limitations

- **Write-only**: No PDF parsing, editing, form filling, encryption, digital signatures, or rendering/rasterization.
- **No font subsetting**: Embedded TrueType CJK fonts include the full font stream (`FlateDecode`-compressed `/FontFile2`) rather than table-level glyph subsetting.
- **No complex shaping**: Does not perform OpenType GSUB/GPOS shaping, BiDi reordering, kerning, or PDF/A conformance tagging.
- **Linux `Sync()` behavior**: `WriteToFile` explicitly calls `std.fs.File.Sync()` before `Close()` and `Rename()`, keeping the package 100% pure Lin (zero FFI). On Linux targets where `File.Sync()` calls `fflush` only (not `fsync`), power-loss durability is not guaranteed until the stdlib uses `fsync`.
- **Concurrent `gzip` under `--race`**: On older Lin `0.20.2` runtimes, the direct-mapped 16,384-slot race table lacked a GC heap-reuse clear hook, causing intermittent false-positive exit 66 when 4 workers ran `gzip.ZlibCompress` concurrently. `TestConcurrentGenerateRace` therefore exercises 4 parallel workers with per-worker font buffers and `SetCompression(false)` (full CJK Type0/Identity-H, image XObjects, arena `xref`, and PDF 1.4 validation), while `FlateDecode` zlib round-trips are verified across all other tests including the 50-page CJK stress test under `--race`.

## License

Apache-2.0 — see [LICENSE](LICENSE).
