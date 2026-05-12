# pandoc-convert

> A document format conversion Skill based on Pandoc, supporting single file and batch conversion for Markdown, DOCX, PDF, HTML, EPUB and more.

基于 Pandoc 的文档格式转换 Skill，支持单文件和批量转换，适用于 Markdown、DOCX、PDF、HTML、EPUB 等多种格式。

## ✨ Features | 功能特性

- **Single File Conversion | 单文件转换** - One command to convert formats without memorizing complex parameters
- **Batch Conversion | 批量转换** - Convert entire directories with directory structure preserved
- **Smart Validation | 智能验证** - Auto-check dependencies, citations, and templates before conversion
- **Chinese Optimization | 中文优化** - Special optimization for Chinese PDF output (xelatex engine)
- **Fault Tolerance | 容错设计** - Batch mode tolerates errors by default, generates detailed reports

## 📦 Supported Formats | 支持格式

| Input | Output |
|-------|--------|
| Markdown (.md, .markdown) | DOCX, PDF, HTML, EPUB |
| DOCX | Markdown |
| HTML | Markdown |
| LaTeX (.tex) | PDF, HTML |
| RST (.rst) | PDF, HTML, DOCX |
| AsciiDoc (.adoc) | PDF, HTML, DOCX |
| Org (.org) | Markdown, HTML |
| Jupyter Notebook (.ipynb) | HTML, PDF, Markdown |

## 🚀 Installation | 安装

### Requirements | 依赖

- [Pandoc](https://pandoc.org/installing.html)
- Python 3.6+ (required only for batch conversion)

### Install Pandoc | 安装 Pandoc

```bash
# macOS
brew install pandoc

# Linux (Ubuntu/Debian)
sudo apt-get install pandoc

# Windows
winget install pandoc
```

Or use the built-in installer script:

```bash
bash scripts/install_pandoc.sh
```

## 📖 Quick Start | 快速开始

### Single File Conversion | 单文件转换

```bash
# Markdown → DOCX (with TOC)
bash scripts/convert.sh input.md -o output.docx --toc

# Markdown → PDF (Chinese)
bash scripts/convert.sh input.md -o output.pdf --pdf-engine xelatex --toc

# Markdown → HTML (standalone)
bash scripts/convert.sh input.md -o output.html --standalone --toc --embed-resources

# DOCX → Markdown (preserve images)
bash scripts/convert.sh input.docx -o output.md --extract-media media
```

### Batch Conversion | 批量转换

```bash
# Convert entire directory to DOCX
python3 scripts/batch_convert.py docs --output-dir out --to docx

# Convert to PDF (Chinese)
python3 scripts/batch_convert.py docs --output-dir out --to pdf --pdf-engine xelatex

# Convert and generate report
python3 scripts/batch_convert.py docs --output-dir out --to html --report out/report.md
```

### PDF with Citations | 带引用生成 PDF

```bash
bash scripts/convert.sh thesis.md -o thesis.pdf \
  --pdf-engine xelatex \
  --citeproc \
  --bibliography refs.bib \
  --csl ieee.csl \
  --toc \
  --number-sections
```

## 📋 Common Options | 常用参数

| Option | Description | 说明 |
|--------|-------------|------|
| `--toc` | Generate table of contents | 生成目录 |
| `--toc-depth 3` | TOC depth | 目录深度 |
| `--standalone` / `-s` | Generate standalone document | 生成独立文档 |
| `--pdf-engine xelatex` | PDF engine (recommended for Chinese) | PDF 引擎（中文推荐） |
| `--citeproc` | Process citations | 处理引用 |
| `--bibliography refs.bib` | Bibliography file | 参考文献文件 |
| `--csl style.csl` | Citation style | 引用样式 |
| `--extract-media media` | Extract media from DOCX | 提取 DOCX 中的媒体文件 |
| `--embed-resources` | Embed resources in HTML | 将资源嵌入 HTML |
| `--reference-doc template.docx` | Custom Word style | 自定义 Word 样式 |

## 📁 Project Structure | 项目结构

```
pandoc-convert/
├── SKILL.md                    # Skill definition file | Skill 定义文件
├── scripts/
│   ├── convert.sh              # Single file conversion | 单文件转换
│   ├── batch_convert.py        # Batch conversion (retry, progress, report) | 批量转换
│   ├── validate.sh             # Conversion validation | 转换验证
│   └── install_pandoc.sh       # Pandoc installer | Pandoc 安装助手
├── references/
│   ├── formats.md              # Format reference | 格式参考
│   ├── workflows.md            # Workflow examples | 工作流示例
│   └── troubleshooting.md      # Troubleshooting | 故障排查
└── tests/
    └── run_tests.sh            # Test script | 测试脚本
```

## ❓ FAQ | 常见问题

### Chinese PDF shows garbled text | PDF 中文乱码

Use `xelatex` engine:

```bash
bash scripts/convert.sh input.md -o output.pdf --pdf-engine xelatex
```

### Conversion failed | 转换失败

Check `references/troubleshooting.md` for detailed solutions.

### Images not displaying in Markdown | Markdown 中图片无法显示

Make sure to use `--resource-path` to specify image paths:

```bash
bash scripts/convert.sh input.md -o output.html --resource-path .:images
```

## 📄 License

MIT