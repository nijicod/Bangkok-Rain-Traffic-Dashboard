# Bangkok Rain & Traffic Dashboard

A self-contained Google Colab notebook and interactive Streamlit dashboard exploring the relationship between rainfall and vehicle detections across Bangkok CCTV cameras (August 25–31, 2026).

## Highlights
* **Pre-processed CCTV Data:** Built from hourly vehicle detection counts across 61,319 CCTV images enhanced with OpenCV and processed with RF-DETR Small.
* **Statistical Modeling:** Refits OLS linear regression models (`scikit-learn`) and reproduces chronological evaluations.
* **Interactive Visualizations:** Includes Altair charts, a PyDeck map, and a reference gallery comparing original and enhanced rainy/dry CCTV snapshots.
* **Zero External Setup:** All app code, prepared hourly data, fitted models, and reference snapshots are bundled inside the notebook.

## How to Run
1. Open `Bangkok_Rain_Traffic_Ngrok.ipynb` in **Google Colab** (standard CPU runtime) or download it to run locally.
2. Run **Sections 1–6** to install dependencies, extract the bundled project files, and verify the data/models.
3. Run **Section 7** with your free [ngrok](https://ngrok.com/) authtoken to launch a public HTTPS link to the Streamlit dashboard (or run `streamlit run bangkok-rain-colab/streamlit_app.py` locally).

## Scope & Limitations
* Estimates **vehicle detections per image** rather than traffic speed, travel time, or congestion severity.
* Retains a 127-frame night quarantine on Camera 139; detector outputs have not undergone independent bounding-box accuracy validation.
