# Quantum and Atom Optics (ZH) — 《量子与原子光学》中文译本

本项目为美国俄勒冈大学物理系 **Daniel A. Steck** 教授经典教材 ***Quantum and Atom Optics*** 的完整简体中文译本（含全书插图与习题），使用 XeLaTeX 排版编译，共 **4 篇 27 章、981 页**。

---

## 目录结构

- `main.tex`：全书主控文件（`ctexbook` 文档类，包含数学/物理宏定义与四篇结构）
- `main.pdf`：编译生成的完整版中文 PDF（981 页）
- `chapters/`：第 1–27 章独立 `.tex` 源文件（`chapter01.tex`–`chapter27.tex`）
- `figures/`：从原书提取并裁剪的各章核心插图
- `references/`：英文原著 PDF（*Quantum and Atom Optics - Daniel A. Steck.pdf*）
- `GLOSSARY.md`：全书术语英中对照、英文保留规范与 LaTeX 排版规范
- `raw_text/`：原书各章提取文本（用于逐段核对）

---

## 翻译与排版规范

1. **完整无删减**：覆盖全书 27 章所有正文、公式推导、算例、脚注及课后习题。
2. **术语英文保留**：量子光学与原子物理中通行使用英文的人名复合术语、模型与缩写（如 `Jaynes–Cummings`、`Rabi`、`Bloch`、`AC Stark`、`Autler–Townes`、`Mollow`、`Casimir–Polder`、`Lindblad`、`Itô` / `Stratonovich`、`Fokker–Planck`、`RWA`、`EIT`、`STIRAP`、`cavity QED`、`qubit` 等）直接保留英文，中英文间留半角空格。
3. **讲义式中文可读性**：拆解长定语与括号嵌套，消除翻译腔，保留原著贴近课堂讲授的设问与节奏。

---

## 本地编译

需要安装有 `ctex`、`amsmath`、`amssymb`、`bm`、`graphicx`、`geometry`、`enumitem`、`booktabs`、`fancyhdr`、`listings`、`hyperref` 等宏包的 TeX 发行版（推荐 TeX Live）：

```bash
xelatex -interaction=nonstopmode main.tex
xelatex -interaction=nonstopmode main.tex
```
