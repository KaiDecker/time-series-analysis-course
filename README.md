# Time Series Analysis Course

[简体中文](README.zh-CN.md)

Student-prepared materials for the **Time Series Analysis** course at Beijing Forestry University. This repository brings together nine Python/Jupyter assignments, course-slide transcriptions, revision materials, and an empirical course paper. The notebooks explain the formulas, modeling choices, diagnostics, forecasts, and intervals alongside executable code.

Repository: [github.com/KaiDecker/time-series-analysis-course](https://github.com/KaiDecker/time-series-analysis-course)

These are personal study materials, not an official university or instructor publication. Course slides, textbooks, and third-party datasets remain subject to their original rights. The repository includes only materials selected for study and reproducibility.

## Read the materials

| Collection | Coverage | Main files |
| --- | --- | --- |
| [Course paper](course_paper/README.md) | Multi-model out-of-sample comparison of Brent oil returns | [PDF](course_paper/output/pdf/paper.pdf) · [Notebook](course_paper/analysis.ipynb) · [LaTeX source](course_paper/tex/paper.tex) |
| [Homework 1](homework1_stationary/) | Stationary time-series modeling and interval forecasts | [Notebook](homework1_stationary/hw1.ipynb) · [CSV](homework1_stationary/年度科学发现数.csv) |
| [Homework 2](homework2_arima_sarima/) | ARIMA and SARIMA modeling | [Notebook](homework2_arima_sarima/hw2.ipynb) · [Data](homework2_arima_sarima/data/) |
| [Homework 3](homework3_exponential_smoothing/) | Exponential smoothing and prediction intervals | [Notebook](homework3_exponential_smoothing/hw3.ipynb) · [Data](homework3_exponential_smoothing/data/) |
| [Homework 4](homework4_residual_autoregression/) | Residual autoregression | [Notebook](homework4_residual_autoregression/hw4.ipynb) · [Data](homework4_residual_autoregression/data/) |
| [Homework 5](homework5_garch/) | GARCH volatility modeling and forecasts | [Notebook](homework5_garch/hw5.ipynb) · [Data](homework5_garch/data/) |
| [Homework 6](homework6_other_models/) | Threshold autoregression (TAR) | [Notebook](homework6_other_models/hw6.ipynb) · [Data](homework6_other_models/data/) |
| [Homework 7](homework7_multivariate/) | Multivariate time series and VAR | [Notebook](homework7_multivariate/hw7.ipynb) · [Data](homework7_multivariate/data/) |
| [Homework 8](homework8_frequency/) | Fourier and frequency-domain models | [Notebook](homework8_frequency/hw8.ipynb) · [Data](homework8_frequency/data/) |
| [Homework 9](homework9_machine_learning/) | Machine learning forecasts and conformal intervals | [Notebook](homework9_machine_learning/hw9.ipynb) · [Data](homework9_machine_learning/data/) |
| [Lecture transcriptions](lecture/) | Editable LaTeX transcriptions and PDFs of selected course materials | Section folders contain sources, page maps, and revision notes |

## Run an assignment

Open the relevant `.ipynb` file in JupyterLab and run its cells in order. The assignment's CSV files are stored in its `data/` directory, except Homework 1, which keeps its single CSV beside the notebook. Start Jupyter from that assignment directory so relative data paths resolve as intended.

```powershell
python -m pip install numpy pandas scipy matplotlib statsmodels arch scikit-learn jupyterlab
Set-Location homework5_garch
jupyter lab
```

Some notebooks use additional libraries. Their import cells identify them. Chinese plot fonts may need to be adjusted for the local operating system.

## Course-paper source

The paper PDF is ready to read. Its editable LaTeX source, generated tables and figures are kept under `course_paper/`. To compile with TeX Live or MiKTeX and XeLaTeX:

```powershell
Set-Location course_paper/tex
xelatex -interaction=nonstopmode -halt-on-error '-output-directory=../output/pdf' paper.tex
xelatex -interaction=nonstopmode -halt-on-error '-output-directory=../output/pdf' paper.tex
```

The paper analysis notebook is self-contained with respect to executable analysis code. Keep the two Brent and WTI CSV snapshots in `course_paper/data/` when reproducing the analysis.

## Repository layout

```text
.
├── course_paper/       # Paper PDF, LaTeX source, analysis notebook, and data
├── homework1_stationary/
├── homework2_arima_sarima/
├── homework3_exponential_smoothing/
├── homework4_residual_autoregression/
├── homework5_garch/
├── homework6_other_models/
├── homework7_multivariate/
├── homework8_frequency/
├── homework9_machine_learning/
├── lecture/            # Course-slide transcriptions and worked exercises
├── LICENSE
├── README.md
└── README.zh-CN.md
```

## Commit messages

Use English [Conventional Commits](https://www.conventionalcommits.org/) with a lowercase type and scope where useful, for example `feat(homework5): add GARCH forecasts`, `fix(paper): correct order sensitivity values`, or `docs(repo): update course index`.

## License and attribution

Original explanatory writing, notebook code, and LaTeX organization are licensed under [CC BY 4.0](LICENSE), except where a file states otherwise. Credit **KaiDecker**, link to [this repository](https://github.com/KaiDecker/time-series-analysis-course) and the license, and indicate changes. Third-party data, course questions, lecture-slide content, and quoted material are not relicensed by this notice and remain subject to their respective rights.
