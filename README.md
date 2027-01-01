# Space Debris Detection

A Streamlit app for detecting and analyzing space debris in uploaded images and videos.

## Run locally

Use Python 3.11, install the dependencies, then start Streamlit:

```powershell
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

The app needs `best.pt`, `best3.pt`, and `random_forest_model.pkl` in the repository root. `packages.txt` installs the Linux libraries OpenCV needs on Streamlit Community Cloud.
The webcam tab uses browser-based WebRTC: open the HTTPS app URL and allow camera access when prompted.
If WebRTC cannot connect through your network, create a Cloudflare TURN key and add `CLOUDFLARE_TURN_KEY_ID` and `CLOUDFLARE_TURN_KEY_API_TOKEN` in the app's Streamlit **Secrets** settings. Never commit these credentials.

## Training source

The Colab notebook is in `training/yolov8_training.ipynb`. It trains YOLOv8s for 50 epochs at 640 image size with batch size 10, using `/content/drive/MyDrive/data/data.yaml`; the dataset itself is not included.

The notebook has later cells that refer to `runs/detect/train2`, while its successful training output uses `runs/detect/train`. Update those paths before rerunning those cells. Its Random Forest section uses four example rows and does not save `random_forest_model.pkl`, so it does not recreate the app's pickle file.

## Publish from your own accounts

1. Create a GitHub repository under your own GitHub account. Upload `app.py`, `requirements.txt`, `packages.txt`, `best.pt`, `best3.pt`, `random_forest_model.pkl`, `training/yolov8_training.ipynb`, plus this README and `.gitignore`. Do not upload generated output folders or sample videos. (The `.gitignore` applies when using Git; if uploading through the GitHub website, select only the needed files.)
2. Sign in to [Streamlit Community Cloud](https://share.streamlit.io/) with your GitHub account and choose **Create app**.
3. Select your repository, the `main` branch, and `app.py` as the entrypoint.
4. In **Advanced settings**, choose Python 3.11, then deploy. Streamlit will provide your shareable `*.streamlit.app` URL.
