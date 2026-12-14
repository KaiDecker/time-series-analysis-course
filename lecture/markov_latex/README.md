# 教材式重排版

以之前的已修订 LaTeX 正文为基线，仅重构版式和文件组织，保留原有修订说明和数学内容。四份早期课件的原始 PDF 未随本轮工程提供，未宣称重新逐页校勘其原始内容。

- `main.tex` 入口；`preamble.tex` 统一样式；`chapters/` 按主题分文件。
- 自动分页，例题标题由计数器编号（原课件编号作为溯源信息保留）。
- 保留原课件页码锚点，`source_page_map.csv` 为新版 PDF 的实际页码对应关系。`source_page_map_previous.csv` 仅为旧版对照档案。
- `revision_log.csv` 保留上一版数学修订记录。
- 用 XeLaTeX 连续编译两次。需要安装 TeX Live 的 ctex、Fandol 和 DejaVu Serif 系统字体；字体不随包分发。
