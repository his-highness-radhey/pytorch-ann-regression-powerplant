# ANN Regression with PyTorch

A regression project using an Artificial Neural Network (ANN) built with **PyTorch** to predict continuous numerical targets. This project was built as part of my Machine Learning & Deep Learning coursework.

The notebook covers the full workflow: training and validation loss tracking, model checkpointing (`best_model.pt`), evaluation using MSE and $R^2$ score, and a side-by-side comparison of predicted vs. actual values.

---

## Dataset

- **Dataset Name:** `[Insert Dataset Name — e.g., Combined Cycle Power Plant (CCPP) Dataset]`
- **Source:** `[Insert Source Link — e.g., UCI Machine Learning Repository / Kaggle]`
- **Task Type:** Supervised Regression (predicting continuous numerical values in the ~430–480 range)
- **Test Split Size:** `1,914` samples

---

## Results

After loading the best saved model weights and evaluating on the test set (**1,914 samples**):

| Metric | Value |
| :--- | :--- |
| **Training MSE** | `21.17` |
| **Testing MSE** | `19.68` |
| **$R^2$ Score** | `0.9312` (~93.12% variance explained) |

### Sample Predictions vs. Actual Values

| Index | Predicted Values | Actual Values |
| :---: | :---: | :---: |
| 0 | 435.77 | 433.27 |
| 1 | 437.46 | 438.16 |
| 2 | 461.28 | 458.42 |
| 3 | 476.12 | 480.82 |
| 4 | 435.79 | 441.41 |
| ... | ... | ... |
| 1911 | 467.79 | 467.80 |
| 1913 | 456.59 | 456.78 |

---

## Project Structure

```text
├── ANN_Regression.ipynb   # Main Jupyter notebook (training, plotting, evaluation)
├── best_model.pt          # Saved PyTorch model state dictionary (best checkpoint)
└── README.md              # Project documentation
