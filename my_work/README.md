# My work: IB2AD0 Data Science & Generative AI

This folder holds my own copies of every module notebook (prefixed `LP_`). I worked through them, completed the seminar tasks, and wrote down what I found in my own words. The lecturer's originals stay untouched in the repo root.

My individual assignment cross-references this folder. The industry I focus on is energy, specifically battery energy storage systems (BESS).

| Folder | What it covers | Module weeks |
|---|---|---|
| `01_python/` | Python foundations | Week 1 |
| `02_data/` | Data engineering, feature engineering, EDA | Weeks 2-3 |
| `03_classic_ml/` | Regression, decision trees, logistic regression, RF/GBDT, hackathon | Weeks 4-5 |
| `04_deep_learning/` | PyTorch, DNNs, ML in practice (imbalance), CNNs | Weeks 6-7 |
| `05_transformers/` | Self-attention, transformer fine-tuning | Weeks 7-8 |
| `06_seminar_tasks/` | Seminar exercises (data cleaning, Olist feature engineering, Titanic EDA, Week 7 rehearsal, RAG with NotebookLM) | Weeks 2-9 |
| `07_bess_capstone/` | My own end-to-end CRISP-DM project on energy storage data | Applied |

Each notebook I worked through ends with a **What I found** section.

## What I solved

| Notebook | Task | Headline finding |
|---|---|---|
| `02_data/LP_2_01` | Exercise: missing items in DataFrames, plus my own BESS table | Lists pad silently, dictionaries raise an error, so always check the shape |
| `02_data/LP_2_02` | Exercise: join types | Join type is a business decision: left vs outer gives 4 vs 5 rows |
| `02_data/LP_2_03` | Exercises: markup, subset | Text-typed prices break maths, so fix dtypes first |
| `03_classic_ml/LP_4_01_Decision_Trees` | Task: re-optimise for recall | Macro recall was the wrong metric; malignant-class recall is what matters |
| `03_classic_ml/LP_5_02` | Hackathon modelling | Found a scaling leak; GBDT best, but the data is the limit |
| `04_deep_learning/LP_6_02` | Exercises 1 and 2: epochs, architecture | 1,000 epochs cut test MSE by 87%, with diminishing returns from size |
| `06_seminar_tasks/S2_Data_Cleaning` | Week 2: identify issues | £7.3m typo, 23 spellings of Wiley, 'na' hidden as text |
| `06_seminar_tasks/S2_Feature_Engineering_Olist` | Week 2: predictive features | Late delivery drives bad reviews (r = −0.31); price barely matters |
| `06_seminar_tasks/S3_EDA_Titanic` | Week 3: EDA | 97% of 1st-class women survived vs 14% of 3rd-class men; Age is MAR |
| `06_seminar_tasks/S4_When_Accuracy_Misleads` | Week 4 question | A 90%-accurate model can catch zero dropouts |
| `06_seminar_tasks/week7_.../LP_7_01, LP_7_02` | Week 7 options A and B | 39% duplicates probably genuine; GBDT best on loans (0.886) |
| `06_seminar_tasks/week7_.../LP_Class_Test` | In-class test (7 Dec) | EDA of life expectancy |
| `07_bess_capstone/LP_BESS_PZU_price_forecasting` | **My own project:** forecasting Romanian PZU prices for battery arbitrage | Winter spread is smallest and widening with solar; GBDT captures 90% of perfect-foresight revenue (naive 87%) |
| `06_seminar_tasks/S8_S9_...md` | Weeks 8–9: Transformer Explainer, NotebookLM RAG | Done in the browser (my notes inside) |

Every other notebook was run end to end and ends with a **What I found** section. Two exceptions: `LP_2_04` needs `fake_sales.xlsx`, which I don't have, and `LP_8_01` needs a GPU (run in Colab).

## Essay cross-reference
_To be completed when the essay is drafted: essay section → notebook → finding._
