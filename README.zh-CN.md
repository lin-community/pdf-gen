# pdf-gen

[English](README.md) | 简体中文

纯 Lin 实现的**只写** PDF 1.4 文档生成器，基于 [`font`](https://github.com/lin-community/font)（`>= 0.1.2`）与 [`gzip`](https://github.com/lin-community/gzip)（`>= 0.3.0`）。

> **定位与边界：** 仅支持生成 PDF 1.4 文件；**不支持** PDF 解析、编辑、表单填写、加密签名或光栅化阅读。如需解析、检查与提取现有 PDF 内容，请使用 [`lin-community/pdf`](https://github.com/lin-community/pdf)。

## 特性

- **扁平 Arena 对象池与精确 `xref` 表**：使用 1-based `List[PdfObj]` 对象池，严格输出 20 字节 `xref` 条目、`startxref` 与 `trailer`，并内置零分配 `AppendPdfNum` 与批量 `AppendSlice` 流序列化辅助函数。
- **`FlateDecode` 压缩**：复用 `gzip.ZlibCompress` 压缩内容流、嵌入字体流、`ToUnicode` CMap 与图像 XObject（可通过 `SetCompression(false)` 关闭）。
- **Standard-14 WinAnsi 字体**：支持 `Helvetica`、`Helvetica-Bold`、`Times-Roman`、`Courier`，严格转义字符串并拒收非 ASCII / 控制字节（**严禁**将原始 UTF-8 塞入 WinAnsi）。
- **TrueType CJK 规范嵌入**：按 PDF 1.4 规范写出 `/Subtype /Type0` + `/Encoding /Identity-H` + `/CIDFontType2` + `/FontDescriptor`（含 `/Length1` 与 `FlateDecode` 的 `/FontFile2`）+ `/W` 字宽数组 + `/ToUnicode` CMap（按 `<= 100` 条 `beginbfchar` 分块）+ 2 字节大端 GID 十六进制串（`<004A...>`）。
- **自动分页表格**：`AddTable(size, TableSpec)` 单遍 $O(N)$ 换行支持 ASCII 与中文混排，跨页自动重复表头，并内置现代商务默认预设（`#F1F5F9` 加粗表头、淡雅 `#F8FAFC` 斑马纹交替行、`#E2E8F0` 细边框、`1.45×` 行高、`TableAlign` 列对齐、可选页眉分隔线与 `Page X / Y` 页脚）。
- **矢量图形与图像 XObject**：支持 `DrawLine`、`DrawRect`（填充/描边/双开）、`DrawImageRgb`（`DeviceRGB`）与 `DrawImageRgba`（`DeviceRGB` + `/SMask` `DeviceGray` 透明通道）。
- **分配前硬预算**：`PdfLimits` 在分配前校验 `maxPages`、`maxObjects`、`maxImageDim` 与 `maxFontBytes`，统一返回结构化 `PdfError`。
- **可移植核心**：`WriteToFile` 隔离在 `@file:When(BuildTarget.HAS_FS)` 中，采用同目录临时文件 → `Sync()` → `Close()` → `Rename()`。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
pdf_gen = { pkg = "lin-community/pdf-gen", version = "0.1.3" }
```

要求 Lin `>=0.22.0`。

## 快速上手

```lin
import pdf_gen

var doc = try pdf_gen.PdfDoc.New(pdf_gen.PdfLimits.Default())
doc.SetTitle("季度报告")
doc.SetAuthor("pdf-gen")

// 可选：注册 TrueType 字体以绘制中文 / Unicode 文本（Type0 / Identity-H）
// try doc.AddFont("NotoSansSC", fontBytes)
// try doc.UseFont("NotoSansSC")

let page = try doc.AddPage(pdf_gen.PageSize.A4())
try doc.DrawText(page, 48.0, 760.0, "Hello PDF 1.4!", 18.0, pdf_gen.PdfColor.Black())
try doc.DrawLine(page, 48.0, 745.0, 547.0, 745.0, 1.0, pdf_gen.PdfColor.Gray(0.4))
try doc.DrawRect(page, 48.0, 680.0, 120.0, 48.0, true, true, 0.75, pdf_gen.PdfColor.Rgb(0.92, 0.95, 1.0), pdf_gen.PdfColor.Rgb(0.2, 0.4, 0.7))

// 自动分页表格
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

## API 概览

| 类型 / 方法 | 说明 |
| :--- | :--- |
| `PdfErrorKind` | `InvalidConfig`、`InvalidCoord`、`LimitExceeded`、`FontError`、`Io` |
| `PdfLimits` | `maxPages` (2000)、`maxObjects` (50000)、`maxImageDim` (4096)、`maxFontBytes` (16 MiB) |
| `PageSize` | `A4()`、`Letter()`、`Custom(wPt, hPt)` |
| `PdfColor` | `Rgb(r, g, b)`、`Black()`、`White()`、`Gray(v)` |
| `TableAlign` | `Left`、`Center`、`Right` 列对齐枚举 |
| `TableSpec` | 表头、数据行、可选 `colWidths`、`colAligns`、字体/字号/边距/配色、`lineHeightFactor`（默认 `1.45`）、`zebraEnabled`/`zebraBgColor`、`headerTextColor`、`repeatHeader`、`headerText`、`footerText`、`showPageNumbers` |
| `PdfDoc.New(limits)` | 创建空文档 |
| `SetTitle` / `SetAuthor` / `SetCompression` | 文档元数据（非 ASCII 自动 UTF-16BE 十六进制编码）与 `FlateDecode` 开关 |
| `AddFont(name, fontBytes)` / `UseFont(name)` | 注册 TrueType 字体并切换当前字体 |
| `AddPage(size) -> I32` / `PageCount() -> I64` | 新增页面与查询页数 |
| `DrawText` / `DrawTextWithFont` | 绘制 WinAnsi（Standard-14）或 2 字节 GID 十六进制（Type0）文本 |
| `DrawLine` / `DrawRect` | 基础线段与矩形矢量图元 |
| `DrawImageRgb` / `DrawImageRgba` | 嵌入 RGB24 或 RGBA8（含 `/SMask`）图像 XObject |
| `AddTable(size, spec)` | 自动分页表格布局 |
| `Render() -> List[U8]` | 确定性、幂等的 PDF 1.4 字节序列化 |
| `WriteToFile(path)` | 临时文件安全写入（仅 `HAS_FS`）：`Sync()` → `Close()` → `Rename()` |

## 测试与验证

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

全部测试在内存中构造紧凑 TrueType 测试字体（含 ASCII 与中文码点），**零外网字体下载**。测试集内置极简 PDF 1.4 自验器，逐条校验 `%PDF-1.4`、`startxref`/`%%EOF`、每条 20 字节 `xref` 偏移精确命中 `N 0 obj`、`stream`/`endstream` 配对与 `/Length`、所有 `/FlateDecode` 流 zlib 解压有效，并覆盖 50 页 × 30 行 × 6 列中文+ASCII 表格压测与 4 协程 `--race` 并发生成测试。

## 性能基准（Performance Baselines）

历史基线，实测环境：[Lin](https://github.com/linlang-dev/lin) `0.20.2`（`aarch64-macos`，`lin bench . --samples 5 --time 200ms`），早于零分配 `AppendPdfNum` 与批量 `AppendSlice` 优化：

| 基准项 | 中位数 | +/- | 均值 | 吞吐 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchGen10PageText` | 24.7 ms | 43.9% | 22.1 ms | - | 1.2 MB | 3,396 |
| `BenchGen20PageTable` | 433.4 ms | 7.8% | 444.4 ms | - | 15.4 MB | 198,297 |
| `BenchFlateStream64KB` | 2.6 ms | 30.4% | 2.9 ms | 24.2 MB/s | 631.8 KB | 42 |
| `BenchEmbedImage` | 27.8 ms | 27.1% | 28.8 ms | 1.7 MB/s | 3.7 MB | 237 |

*说明*：在历史 `0.20.2` 基线中，`BenchGen20PageTable`（580 行 × 5 列，约 20 页）主要耗时与分配来自每个绘制指令的数值格式化（`FmtPdfNum`）；后续版本已替换为零分配 `AppendPdfNum` 与批量 `AppendSlice` 辅助函数。

## 已知限制（Known Limitations）

- **只写不读**：不支持 PDF 解析、编辑、表单填写、加密、数字签名或光栅化。
- **整字库嵌入**：CJK TrueType 字体采用 `FlateDecode` 压缩整份 `/FontFile2` 流嵌入，暂不含表级字形子集化（subsetter）。
- **无复杂排版**：不做 OpenType GSUB/GPOS shaping、BiDi、字距调整或 PDF/A 合规标记。
- **Linux `Sync()` 语义**：`WriteToFile` 在 `Close()` 与 `Rename()` 前显式调用 `std.fs.File.Sync()` 以保持 100% 纯 Lin（零 FFI）；在仅调用 `fflush`（非 `fsync`）的 Linux 标准库实现下，不提供掉电强持久化保证。
- **`--race` 并发 `gzip` 说明**：在较早的 `Lin 0.20.2` 运行时中，16,384 槽直接映射 race 检测表在 GC 回收堆地址时未清理历史，4 协程并发执行 `gzip.ZlibCompress`（短生命周期大哈希表）会偶发误报 exit 66。因此 `TestConcurrentGenerateRace` 使用独立字体缓冲与 `SetCompression(false)` 保留 4 协程真实并发（覆盖 CJK Type0/Identity-H、图像 XObject、arena `xref` 与 PDF 1.4 自验），`FlateDecode` zlib 压缩与解压仍由包含 50 页中文压测在内的其余全部 `--race` 测试覆盖。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
