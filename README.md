# pdf-gen

English | [简体中文](README.zh-CN.md)

Pure-Lin **write-only** PDF 1.4 document generator built on [`font`](https://github.com/lin-community/font) (`>= 0.1.2`) and [`gzip`](https://github.com/lin-community/gzip) (`>= 0.3.0`).

> **Scope:** Generates PDF 1.4 files only. Does **not** parse, edit, fill forms, encrypt/sign, or rasterize existing PDFs — for PDF parsing, inspection, and text/object extraction, use [`lin-community/pdf`](https://github.com/lin-community/pdf).

## Features

- **Flat object arena & exact `xref` serializer**: Deterministic 1-based object pool (`List[PdfObj]`) emitting exact 20-byte `xref` entries, `startxref`, and `trailer`, backed by zero-alloc `AppendPdfNum` and bulk `AppendSlice` stream serialization helpers.
- **FlateDecode compression**: Content streams, embedded font streams, ToUnicode CMaps, and Image XObjects compressed via `gzip.ZlibCompress` (can be toggled with `SetCompression(false)`).
- **Standard-14 WinAnsi fonts**: `Helvetica`, `Helvetica-Bold`, `Times-Roman`, and `Courier` with strict escaping and rejection of non-ASCII / control bytes (raw UTF-8 is **never** dumped into WinAnsi).
- **TrueType CJK embedding (PDF 1.4 spec-compliant)**: Embeds TTF fonts as `/Subtype /Type0` + `/Encoding /Identity-H` + `/CIDFontType2` + `/FontDescriptor` (`/FontFile2` with `/Length1` and `FlateDecode`) + `/W` width array + `/ToUnicode` CMap (chunked into `<= 100` `beginbfchar` blocks) + 2-byte big-endian GID hex strings (`<004A...>`).
- **Auto-paginated tables**: `AddTable(size, TableSpec)` wraps ASCII and CJK cells in a single $O(N)$ pass, repeats headers across page breaks, and ships with a modern business default preset (`#F1F5F9` bold header, subtle `#F8FAFC` zebra rows, `#E2E8F0` borders, `1.45×` line height, per-column `TableAlign`, optional running header divider and `Page X / Y` footer).
- **Vector primitives & images**: `DrawLine`, `DrawRect` (fill/stroke/both), `DrawImageRgb` (`DeviceRGB`), and `DrawImageRgba` (`DeviceRGB` + `/SMask` `DeviceGray`).
- **Pre-allocation safety limits**: `PdfLimits` enforces `maxPages`, `maxObjects`, `maxImageDim`, and `maxFontBytes` before allocation, returning structured `PdfError`.
- **Portable core**: Filesystem persistence (`WriteToFile`) is isolated behind `@file:When(BuildTarget.HAS_FS)` using a same-directory temp file → `Sync()` → `Close()` → `Rename()`.

## Installation

Add `pdf-gen` to `lin.toml`:

```toml
[dependencies]
pdf_gen = { pkg = "lin-community/pdf-gen", version = "0.1.3" }
```

Requires Lin `>=0.22.0`.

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
| `WriteToFile(path)` | Atomic-style write (`HAS_FS` only): temp file → `Sync()` → `Close()` → `Rename()` |

## Testing & Verification

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

All tests run completely offline using a compact synthetic TrueType font (ASCII + CJK codepoints) generated in-memory — no external font downloads. The test suite includes a minimal PDF 1.4 validator checking `%PDF-1.4`, `startxref`/`%%EOF`, every 20-byte `xref` entry hitting exact `N 0 obj`, balanced `stream`/`endstream`, `/Length`, and zlib decompression of all `/FlateDecode` streams, plus a 50-page × 30-row × 6-column CJK+ASCII table stress test and a 4-worker `--race` test.

## Performance Baselines

Historical baseline measured with [Lin](https://github.com/linlang-dev/lin) `0.20.2` (`aarch64-macos`, `lin bench . --samples 5 --time 200ms`), prior to the zero-alloc `AppendPdfNum` and bulk `AppendSlice` helpers:

| Benchmark | Median | +/- | Mean | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchGen10PageText` | 24.7 ms | 43.9% | 22.1 ms | - | 1.2 MB | 3,396 |
| `BenchGen20PageTable` | 433.4 ms | 7.8% | 444.4 ms | - | 15.4 MB | 198,297 |
| `BenchFlateStream64KB` | 2.6 ms | 30.4% | 2.9 ms | 24.2 MB/s | 631.8 KB | 42 |
| `BenchEmbedImage` | 27.8 ms | 27.1% | 28.8 ms | 1.7 MB/s | 3.7 MB | 237 |

*Note:* In the historical `0.20.2` baseline, `BenchGen20PageTable` builds 580 rows × 5 columns (~20 pages) and was dominated by per-operator numeric formatting allocations (`FmtPdfNum`), which have since been replaced with zero-alloc `AppendPdfNum` and bulk `AppendSlice` helpers.

## Known Limitations

- **Write-only**: No PDF parsing, editing, form filling, encryption, digital signatures, or rendering/rasterization.
- **No font subsetting**: Embedded TrueType CJK fonts include the full font stream (`FlateDecode`-compressed `/FontFile2`) rather than table-level glyph subsetting.
- **No complex shaping**: Does not perform OpenType GSUB/GPOS shaping, BiDi reordering, kerning, or PDF/A conformance tagging.
- **Linux `Sync()` behavior**: `WriteToFile` explicitly calls `std.fs.File.Sync()` before `Close()` and `Rename()`, keeping the package 100% pure Lin (zero FFI). On Linux targets where `File.Sync()` calls `fflush` only (not `fsync`), power-loss durability is not guaranteed until the stdlib uses `fsync`.
- **Concurrent `gzip` under `--race`**: On older Lin `0.20.2` runtimes, the direct-mapped 16,384-slot race table lacked a GC heap-reuse clear hook, causing intermittent false-positive exit 66 when 4 workers ran `gzip.ZlibCompress` concurrently. `TestConcurrentGenerateRace` therefore exercises 4 parallel workers with per-worker font buffers and `SetCompression(false)` (full CJK Type0/Identity-H, image XObjects, arena `xref`, and PDF 1.4 validation), while `FlateDecode` zlib round-trips are verified across all other tests including the 50-page CJK stress test under `--race`.

## License

Apache-2.0 — see [LICENSE](LICENSE).
