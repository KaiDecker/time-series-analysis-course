项目名称：1-前言（时间序列分析）电子版

文件说明：
- main.pdf：排版后的电子版 PDF。
- main.tex：可编辑的 XeLaTeX 源文件。
- figures/：从原课件中单独裁切的图表、散点图和流程示意图；未将整页课件截图作为正文。
- fonts/：工程使用的 DejaVu Serif 西文字体及其许可证文件。
- page_map.csv：65页原课件与转换后 PDF 页码的对应表。
- revision_log.csv：第二版中明确修正或补充的记录。
- conversion_notes.txt：转换范围、排版约定和核对说明。

编译方式：
在本目录下运行：
  xelatex main.tex
  xelatex main.tex

中文字体使用 ctex/Fandol，西文字体使用 fonts/ 中的 DejaVu Serif。数学公式由 LaTeX 原生排版。
