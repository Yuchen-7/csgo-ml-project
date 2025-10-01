# 🎯 Predicting Player Impact in CS:GO (R/RStudio)

This repository contains an R/RStudio project that predicts **player impact** in professional CS:GO using **tidymodels** workflows and multiple ML algorithms (Boosted Trees, k-NN, Elastic Net, LASSO, Random Forest).  
The core analysis is in the R Markdown report **`csgo.Rmd`**, which renders to **`csgo.html`** with a custom stylesheet.

Author: **Yuchen Zhu**  
Term: **UCSB Winter 2024**

---

## 📦 Folder Structure (actual)

```
.
├── csgo.Rmd                 # Main analysis + modeling report (R Markdown)
├── csgo.html                # Rendered HTML report
├── styles.css               # Custom CSS for the report
├── corrplot_large.png       # Saved correlation plot
├── data/
│   ├── hltv_csgo.csv        # Source dataset (HLTV CS:GO data)
│   ├── tuned_models/        # Saved tuning results
│   │   ├── boosted.rds
│   │   ├── elastic.rds
│   │   ├── knn.rds
│   │   ├── lasso.rds
│   │   └── rf.rds
│   └── bt_final/            # Final fitted model & predictions on holdout
│       ├── bt_final_train.rds
│       └── final_model.rds
└── image/
    ├── 01.jpg  ├── 02.png  ├── 03.jpg  ├── 04.png  └── 05.jpg
```

> Tip: consider adding `.Rhistory` and `.RData` to `.gitignore`.

---

## 🛠 Requirements

- **R ≥ 4.1** (tested in RStudio)
- Packages used in the analysis:
  - `tidyverse`, `dplyr`, `stringr`, `ggplot2`, `ggrepel`, `scales`, `janitor`
  - `tidymodels`, `yardstick`, `vip`, `discrim`, `MASS`
  - `corrplot`, `corrr`
  - `xgboost`
  - `knitr`

Install everything at once:

```r
install.packages(c(
  "tidyverse","dplyr","stringr","ggplot2","ggrepel","scales","janitor",
  "tidymodels","yardstick","vip","discrim","MASS",
  "corrplot","corrr","xgboost","knitr"
))
```

> Reproducibility: the report sets a seed (`set.seed(7777)`).

---

## 🚀 How to Run

### Option A — RStudio GUI (recommended)
1. Open the repository folder in **RStudio**.
2. Open **`csgo.Rmd`**.
3. Click **Knit** to generate **`csgo.html`** (uses `styles.css` automatically).

### Option B — Command line
```bash
R -e 'rmarkdown::render("csgo.Rmd")'
```

If you prefer not to re-run expensive tuning, the report also **reads pre-saved results** from:
- `data/tuned_models/*.rds` (per-model tuning objects)
- `data/bt_final/*.rds` (final boosted-tree fit + predictions)

---

## 📚 Data

- Source file: **`data/hltv_csgo.csv`** (cleaned via `janitor::clean_names()`).
- The report performs EDA (including a correlation heatmap saved as `corrplot_large.png`) and then builds models on train/test splits.

---

## 🧪 Modeling Pipeline (tidymodels)

- **Recipe**: centering & scaling (`step_center`, `step_scale`).
- **Resampling**: 10-fold stratified CV (`vfold_cv(v=10, strata="impact")`).
- **Models**:
  - Boosted Trees (`xgboost`)
  - k-Nearest Neighbors
  - Elastic Net
  - LASSO
  - Random Forest
- **Tuning**: `tune_grid()` with RMSE as the primary metric; tuned objects saved to `data/tuned_models/`.
- **Final fit**: best boosted-tree model re-fit on training data; artifacts saved to `data/bt_final/`.

**Headline result (from the report):**  
*“Boost Trees #78 with 102 trees, a minimal node size of 40 performed the best with an RMSE of **0.04585**.”*

---

## 📈 Outputs

- **`csgo.html`**: full narrative report (EDA, modeling, evaluation, visuals).
- **`data/bt_final/final_model.rds`**: tibble with predicted vs. actual impact on holdout.
- **`vip`** plots and other visualizations are generated within the report.

---

## 🔄 Reproducing From Scratch

To ignore pre-saved `.rds` files, you can comment out the `read_rds(...)` lines in `csgo.Rmd` and re-run the tuning chunks.  
Note that tuning may take several minutes depending on hardware.

---

## 📌 Notes

- Paths in the code assume the project root as the working directory; run the Rmd from the repo root.
- Images under `image/` are used in the report’s introduction/context sections.

---

## 📜 License

This repository is provided for **educational and research purposes only** (non-commercial).  
Please respect the terms of any third-party data sources used.

---
