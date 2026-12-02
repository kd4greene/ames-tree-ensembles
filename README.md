# From One Tree to 675: Decision Trees vs. Gradient Boosting on Ames Housing

How much does an ensemble beat a single, carefully tuned tree? This project tunes both on the Ames housing data and compares them on the same held-out test set.

## Results
| Model | Tuning | CV MAE | **Test MAE** |
|---|---|---|---|
| Decision tree | depth 9, 96 leaves, 60 features, min split 35 (grid search, absolute-error criterion) | $22,638 | **$22,544** |
| **Gradient boosting** | 675 trees, depth 3, 36 features (iterative parameter sweeps vs. RandomizedSearchCV) | $14,124 | **$14,751** |

**Gradient boosting cut the average pricing error by about 35%**, from roughly $22.5K to $14.8K per home.

## Details worth noting
- Tuned one parameter at a time with a reusable `sweep_parameter` helper and visual diagnostics, which **beat RandomizedSearchCV** ($14,124 vs. $14,222 CV MAE)
- Tracked the **train–CV gap** (about $8K) to keep overfitting visible during model selection

**Skills:** decision trees · gradient boosting · hyperparameter search strategies · overfitting control

<sub>Built for Machine Learning Fundamentals (DX603), M.S. in Data Science and Artificial Intelligence, Boston University, Spring 2026.</sub>
