# 时间序列分析课程资料

[English](README.md)

本仓库整理了北京林业大学《时间序列分析》课程的个人学习资料，包括九次 Python/Jupyter 作业、部分课件电子版、复习材料和一篇实证分析课程论文。Notebook 将公式、建模选择、诊断、预测和区间估计说明与可运行代码放在一起。

仓库地址：[github.com/KaiDecker/time-series-analysis-course](https://github.com/KaiDecker/time-series-analysis-course)

这些内容是个人学习整理，不代表学校或教师的官方出版物。课程课件、教材和第三方数据仍受其原有权利约束。本仓库仅收录学习与复现所需的选定材料。

## 资料索引

| 资料 | 内容 | 主要文件 |
| --- | --- | --- |
| [课程论文](course_paper/README.md) | Brent 原油收益率多模型样本外比较 | [PDF](course_paper/output/pdf/paper.pdf) · [Notebook](course_paper/analysis.ipynb) · [LaTeX 源码](course_paper/tex/paper.tex) |
| [作业一](homework1_stationary/) | 平稳时间序列建模与区间预测 | [Notebook](homework1_stationary/hw1.ipynb) · [CSV](homework1_stationary/年度科学发现数.csv) |
| [作业二](homework2_arima_sarima/) | ARIMA 与 SARIMA 建模 | [Notebook](homework2_arima_sarima/hw2.ipynb) · [数据](homework2_arima_sarima/data/) |
| [作业三](homework3_exponential_smoothing/) | 指数平滑与区间预测 | [Notebook](homework3_exponential_smoothing/hw3.ipynb) · [数据](homework3_exponential_smoothing/data/) |
| [作业四](homework4_residual_autoregression/) | 残差自回归 | [Notebook](homework4_residual_autoregression/hw4.ipynb) · [数据](homework4_residual_autoregression/data/) |
| [作业五](homework5_garch/) | GARCH 波动建模与预测 | [Notebook](homework5_garch/hw5.ipynb) · [数据](homework5_garch/data/) |
| [作业六](homework6_other_models/) | 门限自回归（TAR） | [Notebook](homework6_other_models/hw6.ipynb) · [数据](homework6_other_models/data/) |
| [作业七](homework7_multivariate/) | 多元时间序列与 VAR | [Notebook](homework7_multivariate/hw7.ipynb) · [数据](homework7_multivariate/data/) |
| [作业八](homework8_frequency/) | 傅里叶谐波与频域模型 | [Notebook](homework8_frequency/hw8.ipynb) · [数据](homework8_frequency/data/) |
| [作业九](homework9_machine_learning/) | 机器学习预测与保形区间 | [Notebook](homework9_machine_learning/hw9.ipynb) · [数据](homework9_machine_learning/data/) |
| [课件电子版](lecture/) | 选定课程材料的 LaTeX 转写与 PDF | 各子目录含源码、页码映射和修订说明 |

## 运行作业

使用 JupyterLab 打开相应的 `.ipynb` 文件并按顺序运行代码单元。作业 CSV 放在各自目录的 `data/` 子目录中，作业一的 CSV 与 Notebook 同目录。请从对应作业目录启动 Jupyter，以便相对路径正确读取数据。

```powershell
python -m pip install numpy pandas scipy matplotlib statsmodels arch scikit-learn jupyterlab
Set-Location homework5_garch
jupyter lab
```

部分 Notebook 可能使用其他库，所需模块可在导入代码单元中查看。不同操作系统需要时，可在 Notebook 中将中文绘图字体调整为本机已安装字体。

## 课程论文源码

论文 PDF 可直接阅读，LaTeX 源码、生成的表格和图形位于 `course_paper/`。安装 TeX Live 或 MiKTeX 与 XeLaTeX 后，可在课程论文目录编译：

```powershell
Set-Location course_paper/tex
xelatex -interaction=nonstopmode -halt-on-error '-output-directory=../output/pdf' paper.tex
xelatex -interaction=nonstopmode -halt-on-error '-output-directory=../output/pdf' paper.tex
```

论文分析 Notebook 包含完整的分析代码。复现实证结果时，将 Brent 和 WTI 两份 CSV 保存在 `course_paper/data/`。

## 仓库结构

```text
.
├── course_paper/       # 课程论文 PDF、LaTeX 源码、分析 Notebook 和数据
├── homework1_stationary/
├── homework2_arima_sarima/
├── homework3_exponential_smoothing/
├── homework4_residual_autoregression/
├── homework5_garch/
├── homework6_other_models/
├── homework7_multivariate/
├── homework8_frequency/
├── homework9_machine_learning/
├── lecture/            # 课件转写与例题解答
├── LICENSE
├── README.md
└── README.zh-CN.md
```

## 提交信息

提交信息使用全英文 [Conventional Commits](https://www.conventionalcommits.org/)，类型和范围使用小写，例如 `feat(homework5): add GARCH forecasts`、`fix(paper): correct order sensitivity values` 或 `docs(repo): update course index`。

## 许可证与署名

原创说明文字、Notebook 代码和 LaTeX 组织方式采用 [CC BY 4.0](LICENSE)，文件另有说明的除外。转载或改编时请署名 **KaiDecker**，链接[本仓库](https://github.com/KaiDecker/time-series-analysis-course)和许可证，并注明修改。第三方数据、课程题目、课件内容和引用材料不因本声明而重新授权，仍遵循各自权利人的许可与要求。
