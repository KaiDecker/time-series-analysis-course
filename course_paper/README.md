# 课程论文：布伦特原油价格与收益率的多模型预测比较

本目录包含课程论文的可读 PDF、LaTeX 源文件、执行分析所需的 Notebook 和数据快照。

| 文件 | 说明 |
| --- | --- |
| `output/pdf/paper.pdf` | 课程论文 PDF |
| `analysis.ipynb` | 完整数据处理、建模、诊断、预测、区间评价和图表代码 |
| `data/brent_daily.csv`、`data/wti_daily.csv` | EIA Brent 与 WTI 日度现货价格快照 |
| `tex/paper.tex` | 论文主文件 |
| `tex/frontmatter.tex` | 封面、摘要与关键词 |
| `tex/generated/` | 论文中使用的结果表与数字宏 |
| `results/figures/` | 论文引用的图形 |

Notebook 将样本按时间分为训练、验证和最终检验期，比较 ARIMA、指数平滑、TAR、VAR、频域谐波回归、MLP 与 GARCH。Notebook 单元包括公式说明、逐期预测、残差诊断、样本外指标、全部图形代码和结果表。运行前请安装 `numpy`、`pandas`、`scipy`、`matplotlib`、`statsmodels`、`arch`、`scikit-learn` 与 Jupyter。

```powershell
Set-Location course_paper
jupyter lab analysis.ipynb
```

复现后，CSV 和图形将写入 `results/`。编译论文需安装 XeLaTeX 与 CTeX，并从 `tex/` 执行：

```powershell
xelatex -interaction=nonstopmode -halt-on-error '-output-directory=../output/pdf' paper.tex
xelatex -interaction=nonstopmode -halt-on-error '-output-directory=../output/pdf' paper.tex
```

研究设计、数据定义和结果解释见论文正文。数据及课程材料仍受相应权利约束。
