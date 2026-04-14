# Stock Price Prediction (LSTM)

This project implements an LSTM-based multi-stock price prediction model using PyTorch. The model takes the past 60 days of closing prices and trading volumes as input to predict the next trading day's closing price.

---

## Directory Structure

```
stock-price-prediction/
├── Datasets/                     # Raw and processed data
│   └── stock-dataset/
│       ├── all_stocks_5yr.csv    # Original Kaggle dataset (full 5-year daily data for 505 stocks)
│       ├── df_featured.csv       # Optional feature-engineered data
│       └── ...
├── Results/                      # Model outputs and evaluation results
│   └── Result1/
│       ├── multi_stock_lstm.pth  # Trained model weights + scaler (loadable)
│       ├── stock_metrics.csv     # Evaluation metrics per stock (MSE/RMSE/MAE/MAPE/R2)
│       ├── loss_curve.png        # Training/validation loss curve plot
│       ├── scatter_fig.png       # True vs predicted scatter plot
│       ├── AMD.png               # Example stock: predicted vs actual time series
│       └── ...
├── stock-prediction.ipynb        # Colab / Jupyter end-to-end training + evaluation notebook
└── README.md                     # This documentation file
```

---

## Dataset Path Configuration

The dataset for this project is located at:

- `stock-price-prediction/Datasets/stock-dataset/all_stocks_5yr.csv`

In the Colab environment, the default paths in the notebook are set to Google Drive paths (you need to modify them to your own mounted drive path):

```python
# First step in Colab: mount Google Drive
from google.colab import drive
drive.mount('/content/drive/')

# Set data path (adjust according to your Drive path)
data_path = "/content/drive/MyDrive/Colab Notebooks/stock-price-prediction/Datasets/stock-dataset"

# Result save path
save_path = "/content/drive/MyDrive/Colab Notebooks/stock-price-prediction/Results/Result1"
```

> ✅ If you are running locally (not in Colab), you can change `data_path` and `save_path` to relative paths within this repository, for example:
>
> ```python
> data_path = "./Datasets/stock-dataset"
> save_path = "./Results/Result1"
> ```

---

## Explanation of Result Files

The results directory (`Results/Result1/`) currently contains:

- `multi_stock_lstm.pth`: Saved model and scaler objects from training, can be loaded directly for inference or evaluation.
- `stock_metrics.csv`: Evaluation data per stock (MSE, RMSE, MAE, MAPE, R2).
- `loss_curve.png`: Training/validation loss curve.
- `scatter_fig.png`: Scatter plot of predicted vs actual prices.
- `*.png`: Time series predictions for selected stocks (e.g., AMD, NVDA, etc.).

---

## How to Run in Colab

1. **Open Colab** and upload `stock-prediction.ipynb` to Colab (or open the GitHub link directly in Colab).
2. **Mount Google Drive**: Run `drive.mount('/content/drive/')` and authorize.
3. **Modify paths**: Ensure `data_path` / `save_path` point to your directory in Drive (refer to the example above).
4. **Run the cells**: Execute cells sequentially from the first one to complete data preprocessing, model training, evaluation, and result saving.
5. **View results**: In the Colab file browser on the left, navigate to `Results/Result1/` to see the generated `.png` and `.csv` files.

---

## Dependencies (Recommended)

No additional installation is typically required in Colab. If running locally, ensure your environment includes:

- Python 3.8+
- torch
- pandas
- numpy
- scikit-learn
- matplotlib
- tqdm

You can install them using:

```bash
pip install torch pandas numpy scikit-learn matplotlib tqdm
```

---

## Notes

- If you need to run locally without Colab, you can simply execute `jupyter notebook` in your terminal and open `stock-prediction.ipynb`.
- To generate more analysis plots for specific stocks, modify the `sample_tickers` list in `stock-prediction.ipynb`.