# 🚗 AI-Powered Car Price Prediction Platform

An end-to-end machine learning platform that predicts the resale value of a
used car, built with **scikit-learn** (Random Forest Regressor) and
**Streamlit**. Structured as a multi-tab platform, not just a single-form app.

- **Model performance:** R² ≈ 0.96, MAE ≈ ₹0.66 Lakhs on held-out test data
- **Inputs used:** car model, age, current showroom price, kms driven,
  fuel type, seller type, transmission, and ownership history
- **Platform tabs:**
  - 🔮 **Predict** — real-time price estimate with a confidence range and per-prediction feature breakdown
  - 📊 **Model Insights** — global feature importance, model metrics, training data snapshot
  - 🕓 **Prediction History** — session log of every prediction made, downloadable as CSV
  - ℹ️ **About** — pipeline and tech stack overview

## Files
| File | Purpose |
|---|---|
| `generate_data.py` | Builds the training dataset (`car_data.csv`) |
| `train_model.py` | Trains the Random Forest model, saves `car_price_model.pkl` |
| `app.py` | The Streamlit web app |
| `car_data.csv` | The dataset used for training |
| `car_price_model.pkl` | The trained model + encoders (already generated) |
| `requirements.txt` | Python dependencies |

## Run locally
```bash
pip install -r requirements.txt
streamlit run app.py
```
Opens at `http://localhost:8501`.

## Deploy for free with a public link (Streamlit Community Cloud)
This is the easiest way to get a real, shareable URL for your resume.

1. **Create a GitHub repo** and push this entire folder to it
   (all 6 files above — the `.pkl` file must be included).
2. Go to **[share.streamlit.io](https://share.streamlit.io)** and sign in
   with your GitHub account.
3. Click **"New app"**, select your repo, branch (`main`), and set the
   main file path to `app.py`.
4. Click **Deploy**. Streamlit installs `requirements.txt` and builds your
   app automatically — takes 2–3 minutes.
5. You'll get a public URL like:
   `https://your-username-car-price-predictor.streamlit.app`
6. **Put that link directly in your resume and LinkedIn** under this
   project — this is the "deployed and usable" proof recruiters look for.

### Alternative free hosts
- **Render** (render.com) — good if you'd rather deploy a Flask version
- **Hugging Face Spaces** (huggingface.co/spaces) — also free, supports
  Streamlit natively, and doubles as a portfolio signal since recruiters
  in ML/DS recognize HF Spaces

## Using your own real dataset
Swap `car_data.csv` for a real dataset (e.g., the CarDekho used-cars
dataset from Kaggle) with the same column names, then re-run
`train_model.py` to retrain on real data before deploying. This synthetic
dataset is provided so the pipeline runs end-to-end out of the box —
using it as-is for a resume claim would be misrepresenting your project;
swap in real data before you list this as a completed project.

## Resume bullet you can use
> Built and deployed an end-to-end ML web app predicting used-car resale
> prices (Random Forest, R² 0.96) using scikit-learn and Streamlit;
> deployed live on Streamlit Community Cloud — [live link]
