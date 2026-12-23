# Instagram Reach Analysis

Explores how a synthetic set of posts might be used to measure reach, channel mix, and profile visits.

## How it works

1. Generate format, posting-time, audience, channel, and visit fields.
2. Plot each channel's share and examine profile visits relative to reach.
3. Fit a gradient boosting regressor and compare held-out reach predictions with a training-set median baseline.

## Run locally

**Stack:** Python, Jupyter Notebook, NumPy, pandas, Matplotlib, scikit-learn.

1. Download or clone this repository and open its folder in a terminal.
2. Install dependencies, then open the notebook:

   ```bash
   python -m pip install notebook numpy pandas matplotlib scikit-learn
   jupyter notebook instagram-reach-analysis-reimplementation.ipynb
   ```

3. Run the cells from top to bottom. No separate dataset is required.

## Repository layout

- [`instagram-reach-analysis-reimplementation.ipynb`](instagram-reach-analysis-reimplementation.ipynb): Project notebook.

## Scope

No social accounts, posts, comments, or scraped data are used. The demo does not suggest an optimal posting strategy.

This notebook is a fresh educational reimplementation of the project idea. It does not include copied tutorial code, credentials, or saved results.
