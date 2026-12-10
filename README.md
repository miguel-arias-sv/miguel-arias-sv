# Miguel Arias
📈 Interdisciplinary data enthusiast, specialist with experience in economic analysis, government policy, and applied social research. 

🌐 **Portfolio: [miguel-arias-sv.github.io](https://miguel-arias-sv.github.io/)**, my projects, experience and resume on one page.

🆕 Curating and uploading selected repositories. I might also upload educational material in English and Spanish.

- 🔭 Data-driven professional with a passion for using technology to create fairer societies. 
- 🌱 Interested in AI applications to community problems

---
## 📌 Featured academic work

**[coincidence-Shapley-serial](https://github.com/christiantrudeau/coincidence-Shapley-serial)**: replication package for the numerical study in *"On the (non-)coincidence of the serial and Shapley solutions in multi-server queueing and scheduling problems"*, by Sreoshi Banerjee and Christian Trudeau.
As research assistant at the University of Windsor, I prepared, tested and documented it:
- 78,480 simulated scheduling problems, with an exact dynamic program for the Shapley value
- Automated checks on Windows, macOS and Linux
- Double-click launchers and a Colab notebook, so anyone can reproduce the results without setting up Python

**[cchs-rx-income-gradient](https://github.com/miguel-arias-sv/cchs-rx-income-gradient)**: who skips prescriptions because of cost? Graduate research paper on how cost-related prescription non-adherence varies with household income in Canada, using the 2022 Canadian Community Health Survey:
- Survey-weighted linear probability models on 39,724 adults, with standard errors from Statistics Canada's 1,000 bootstrap weights, step tests across all five income quintiles, and logit, provincial-income and missing-data robustness checks
- Adults in the lowest income fifth are 9.2 percentage points more likely than those in the highest to skip or delay a prescription because of cost; the gap persists among the insured and is concentrated before age 65, a baseline for evaluating the Pharmacare Act
- Reproducible without sharing the microdata: numbered Python scripts, every estimate and the chart, and a literature search of 563 screened studies

**[rbc-model-r](https://github.com/miguel-arias-sv/rbc-model-r)**: a real business cycle model of the economy, solved by hand in R, from my graduate coursework in Economics ([website](https://miguel-arias-sv.github.io/rbc-model-r/) · [run it in Colab](https://colab.research.google.com/github/miguel-arias-sv/rbc-model-r/blob/main/notebook/rbc_model.ipynb)):
- Log-linearized and solved with the method of undetermined coefficients in base R, with no packages; a second method (Blanchard-Kahn) gives the same answer to 15 digits
- How output, consumption, investment, hours and capital respond to a technology shock, and the business-cycle statistics the model produces
- A page that maps each step to the MATLAB/Dynare workflow, a Quarto website, and automated checks on Windows, macOS and Linux

**[micro-theory-lab](https://github.com/miguel-arias-sv/micro-theory-lab)**: graduate microeconomic theory you can move, in 13 short lessons that follow Jehle and Reny's *Advanced Microeconomic Theory* ([website](https://miguel-arias-sv.github.io/micro-theory-lab/) · [run it in Colab](https://colab.research.google.com/github/miguel-arias-sv/micro-theory-lab/blob/main/notebooks/1-consumer.ipynb)):
- A live graph in every lesson: sliders on the coefficients redraw indifference curves, cost curves or an Edgeworth box, with Python running in the browser (Shiny and Shinylive), so there is nothing to install
- The theorems as checks: every formula is tested against Roy's identity, Shephard's lemma, the Slutsky equation, Hotelling's lemma and Walras' law, on Windows, macOS and Linux
- A Quarto book with a printable PDF, three exercise sets and three Colab notebooks, built around one idea: AI drafts, theory verifies

---
## 🧰 Featured projects

- **[toronto-311-equity](https://github.com/miguel-arias-sv/toronto-311-equity)**: who asks the city for help? 1.4 million Toronto 311 service requests compared ward by ward with the 2021 Census ([interactive website](https://miguel-arias-sv.github.io/toronto-311-equity/)). A Python and SQL (DuckDB) pipeline repairs the City's open data files without dropping a row, sorts about 900 request types into five groups and joins them to income, housing and immigration by ward. The website has a ward map, a chart to compare any two traits and a page to explore each ward. Among wards with similar income and housing, those with more recent newcomers report fewer public-space problems, which points to knowing that 311 exists. Automated checks run on Windows, macOS and Linux every month as the City updates the data.
- **[BetterMarkItDown](https://github.com/miguel-arias-sv/BetterMarkItDown)**: turns scanned and image-heavy PDFs (textbooks, papers, lecture notes) into Markdown, with a vision model reading the pages that have no usable text. It has a Windows installer, works with Gemini or with small local models, and checks the computer's memory before loading one. Testing it on an 8 GB Mac showed which local models a small computer can really run.
- **[cappy-buddy-ai](https://github.com/miguel-arias-sv/cappy-buddy-ai)**: a tiny pixel capybara that floats on the desktop and shows what your AI agents are doing, even when they go quiet. Written in Rust, built first for Windows and then for macOS.

---
## 🛠️ Skills

<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/r/r-original.svg" alt="R" width="40" height="40"/>
  <img src="assets/claude-code.svg" alt="Claude Code" title="Claude Code" width="40" height="40"/>
</p>

I usually work with Python, R and SQL. I have also used JavaScript across Google products (Apps Script, Google Earth Engine and Google Cloud Platform), and learned the basics in Harvard's CS50.
- **Python**: pandas, numpy, polars, matplotlib, plotnine, statsmodels, duckdb, plotly, scikit-learn, tensorflow, keras, pytorch, jupyter, streamlit, shiny, sqlalchemy, transformers, nltk
- **R**: tidyverse, caret, forecast, lubridate, shiny, ggplot2, tidymodels, randomforest, torch, tidytext, quarto
- **JavaScript**: Google Apps Script, Google Earth Engine, Google Charts, Plotly.js, Google Sheets API, Firebase

These days I build with Claude Code, alongside Gemini API calls and local models from Hugging Face, and test what I make on both Windows and macOS: what installs cleanly, what a small computer can run, and what each system needs to behave the same way.

### 📊 Quantitative methods
Trained in statistical analysis, from time series to panel data, I have applied PCA, KNN, Random Forest and other machine learning methods in econometrics, environmental sciences and public health. My Graduate Studies in Economics added the theory behind the tools:
- **Applied econometrics**: the linear regression model, its inference and diagnostics, prediction and goodness of fit, indicator variables and heteroskedasticity
- **Financial econometrics**: ARMA modelling and forecasting, logit and probit models, maximum likelihood, and quantile regression, to look beyond the average effect
- **Microeconomic theory**: consumer and producer theory, duality, choice under uncertainty and general equilibrium, the models that tell you whether a demand system or a cost function is consistent at all
- **Macroeconomic theory**: dynamic general equilibrium models, from household and firm decisions to competitive equilibrium, money and inflation, and real business cycle models solved by computer

Macroeconomics changed how I read data. A trend line or a dashboard shows what moved; a model of households, firms and markets that react to prices and expectations helps explain why, and what could change under a different policy, such as a tax, an interest rate or a shock to productivity. Writing those assumptions down makes them explicit, so they can be checked against the data instead of staying hidden in it. For informed decision-making, that is the difference between extending a trend and asking how people will respond, and it is the bridge I want to build between data, economics and public policy.

---
## 🎓 Education
- BS in Economics [UCA, El Salvador]
- MS in Data Science [Immune Technology Institute, Spain; UMECIT, Panama]
- Graduate Studies in Economics [University of Windsor, Ontario, Canada]

---
## 🧑🏽‍💻 Certifications
- Google Cloud Digital Leader [Expires: Dec 30, 2027]
- Google Associate Cloud Engineer [Expires: Sep 17, 2029]

---
## 📫 Contact
- 🌐 [Portfolio](https://miguel-arias-sv.github.io/): projects, experience and resume on one page
- ✉️ Email: miguel.arias.data@gmail.com
- 🔗 [LinkedIn](https://linkedin.com/in/miguelgarias95): an organized record of my experience
- 🔗 [Credly](https://www.credly.com/users/miguel-geovanny-arias-rodas/badges/credly): my Google Cloud certifications
- 🔗 [ORCID](https://orcid.org/0000-0001-5346-0770): my academic research
- 🔗 [Instagram](https://www.instagram.com/datawithmiguel): my professional account, in English
