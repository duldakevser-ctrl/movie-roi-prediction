# Ranking films by box-office ROI before release

DSA101, Group 4. Code and results of the final paper.

**Question.** Can information that is available before release rank films by return on investment, measured as `log(revenue / budget)`?

**Answer.** Partly. On 454 later films (October 2023 to December 2025), LightGBM reaches a mean within-year Spearman correlation of 0.480 [0.386, 0.561]. A rule that simply picks the lowest budgets reaches −0.037 [−0.132, 0.067]. Ridge regression does as well as LightGBM (0.502 [0.414, 0.581]). The models give a useful shortlist, but they do not reliably name the single best film of a year.

## Data

The data are not in this repository. They contain TMDB, IMDb, Box Office Mojo and The Numbers content, and we do not claim a right to redistribute it. The files here show no budget, revenue or return of a single film. They keep film ids, titles, years, links to the sources, our decisions and the predictions of the models.

For the course, the whole project is submitted as one notebook, `Group4_Final_Notebook.ipynb`. It joins the four notebooks below, has the data inside and runs from top to bottom without any other file. It is not published here because it contains the data.

## What is in this repository

| File or folder | Content |
|---|---|
| `final_master_dataset.ipynb` | Cleans the data, checks revenues against Box Office Mojo and builds the training and validation files |
| `roi_model_notebook.ipynb` | Trains and tests ridge regression, XGBoost and LightGBM, and writes every result table and figure |
| `Group4_masterdataset.ipynb` | The first step: merging five Kaggle datasets into the checkpoint file. Its outputs are left out because they list films; the row counts are in its first cell |
| `reconstruct_validation_observed_2023Q4_2025.ipynb` | Selection of the 760 validation films |
| `decisions/` | Our source checks and decisions that `final_master_dataset.ipynb` applies, without the amounts |
| `output/` | Report and row counts of the data run |
| `ml_output/` | Result tables, figures, predictions and the report of the model run |
| `requirements.txt` | Python packages |

## How to run

The notebooks here show our code. The results are in `output/` and `ml_output/`. To run the notebooks again you need three data folders that are not published (see Data): `inputs/`, `cache/` and the full version of `decisions/` with the amounts. With these folders next to the notebooks:

1. Use Python 3.12 or newer and run `pip install -r requirements.txt`.
2. Run `final_master_dataset.ipynb` (about 2 minutes), then `roi_model_notebook.ipynb` (about 3 to 10 minutes). Both find the folder by themselves, and no API key is needed.

The other two notebooks document earlier steps. `Group4_masterdataset.ipynb` needs manual file steps, and Kaggle has updated its source since our run, so a new run gives different counts. `reconstruct_validation_observed_2023Q4_2025.ipynb` needs the file `inputs/master_dataset_06_2023Q4_2025.csv`.

## Where each result in the paper comes from

`T` stands for `ml_output/tables/` and `F` for `ml_output/figures/`.

| Result in the paper | Notebook and step | File |
|---|---|---|
| Table I, 443,898 to 25,291 films | `Group4_masterdataset.ipynb` | row counts in its first cell |
| Table I, selection of the 760 films | `reconstruct_validation_observed_2023Q4_2025.ipynb` | row counts in its first cell |
| Table I, 25,291 to 5,791 films and 760 to 454 films | `final_master_dataset.ipynb` | `output/REPORT.md`, sections 3 and 4 |
| Hand checks of 30 + 30 values, 51 non-English films | `final_master_dataset.ipynb`, Steps 8, 13 and 15 | `decisions/human_check_30_reviewed.csv`, `bom_fix_check_30_reviewed.csv`, `home_market_check_51.csv` |
| Table II | `roi_model_notebook.ipynb`, Step M31 | `T/table19_summary_of_target_films.csv` |
| Table III | Steps M14 and M25 | `T/table08_main_results_2019_2023.csv`, `T/table14_heldout_validation_results.csv` |
| Differences between models | Steps M14 and M25 | `T/table09_paired_differences_2019_2023.csv`, `T/table15_heldout_paired_differences.csv` |
| Ranks of the actual winners | Step M16 | `T/table11_real_winners_2019_2023.csv` |
| Table IV and the proxy ablation | Steps M17 and M19 to M24 | `T/table13_robustness_ablation.csv` |
| Five random seeds | Step M18 | `T/table12_seeds.csv` |
| Sanity checks and tree counts | Steps M5, M8 and M13 | `T/table03_leakage_scan.csv`, `T/table06_early_stopping_rules.csv`, `T/table07_tree_counts.csv` |
| Fig. 1 | Step M26 | `F/fig01_main_result.png` |
| Fig. 2 | Step M15 | `F/fig03_budget_bands.png`, `T/table10_budget_bands_2019_2023.csv` |
| Fig. 3 | Step M27 | `F/fig05_shap_importance.png`, `T/table17_shap_importance.csv` |

## Decision files

These files show what we checked and decided for each film. The amounts are left out, also in the notes. Most notes are in Turkish.

| File in `decisions/` | Content |
|---|---|
| `temizlik_plani.csv` | Cleaning plan: missing runtimes, short films, values to fill or remove |
| `supheli_filmler_kontrol.csv`, `dogrulama_supheli_kontrol.csv` | Source checks of films with a suspicious return, in both sets and in the validation set |
| `proxy_kontrol_listesi.csv` | Source checks of well-known films whose budget or revenue had been estimated |
| `streaming_aday_listesi.csv`, `streaming_candidates_extra.csv` | Lists of possible streaming releases |
| `streaming_decisions.csv` | Decisions for 373 of them: `streaming` or `theatrical` |
| `bom_manual_decisions.csv` | Decisions for 299 large mismatches with Box Office Mojo: `keep`, `replace` or `blank` (empty = left open) |
| `step8_verified_fixes.csv` | 51 single corrections applied in Step 8, with source and reason. In the course notebook this list is part of the code |
| `home_market_check_51.csv` | Home-market check of 51 non-English films (applied in Step 8 of the notebook) |
| `human_check_30_reviewed.csv`, `bom_fix_check_30_reviewed.csv` | The two hand checks of 30 random values each |

Words used in the Turkish files: `karar` = decision, `doğru` = correct, `düzelt` = replace, `doldur` = fill, `kaldır` = remove, `işaretle: sinema_disi` = mark as non-theatrical, `hasilat` = revenue, `butce` = budget.

The notebooks sometimes mention the team's working files (`kararlar/`, `BOM_TEST_PROMPT.md`, checklist numbers). They are not needed to run anything.

## Sources and licences

| Source | Licence stated on Kaggle |
|---|---|
| [TMDB + IMDB Merged Movies Dataset](https://www.kaggle.com/datasets/ggtejas/tmdb-imdb-merged-movies-dataset) | CC BY-NC-SA 4.0 |
| [Full TMDB Movies Dataset 2024 (1M Movies)](https://www.kaggle.com/datasets/asaniczka/tmdb-movies-dataset-2023-930k-movies) | ODC-By |
| [TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) | TMDB terms of use |
| [Top 1000 Highest Grossing Movies](https://www.kaggle.com/datasets/sanjeetsinghnaik/top-1000-highest-grossing-movies) | CC0 |
| [Global Movie Database: A Comprehensive Overview](https://www.kaggle.com/datasets/mehmetisik/movie-metadata) | not stated |
| [The Ultimate 1Million Movies Dataset (TMDB + IMDb)](https://www.kaggle.com/datasets/alanvourch/tmdb-movies-daily-updates) | Apache 2.0 |

Budgets and revenues were checked against Box Office Mojo, The Numbers and Wikipedia. The data were used for a course project only.

**TMDB terms.** [TMDB's API terms](https://www.themoviedb.org/api-terms-of-use) allow non-commercial use with attribution. They do not allow TMDB content to be used to train machine-learning models without a written agreement. For this reason the data and the trained model are not published here, and any further use of this work needs TMDB's permission.

This project uses TMDB and the TMDB APIs but is not endorsed, certified, or otherwise approved by TMDB.

## Use of AI tools

Gemini (Google) and ChatGPT (OpenAI) were used for coding, for preparing the proposal, the project plan and the checkpoint presentation, and for advice on merging and cleaning the data, leakage, feature design, the KNN and ridge estimates, models, metrics, SHAP and the interpretation of results. ChatGPT wrote part of the code of `Group4_masterdataset.ipynb`. OpenAI Codex was used to build and check the validation file. Claude (Anthropic) wrote most of the code of `final_master_dataset.ipynb` and `roi_model_notebook.ipynb` to our specification, ran it, wrote the scripts that cleaned the data and collected figures, and proposed most of the source-check decisions in `decisions/`. The statement on AI tools in the paper gives the details.
