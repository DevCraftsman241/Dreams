# Dreams Clearance Tickets — Phone Web App (Locked v7)

This is a tiny **FastAPI** app so you can do the whole workflow **from your phone**:

- Open the page on your phone
- Take a photo of the list (or upload a PDF)
- Tap **Generate PDF**
- It returns a **print‑ready PDF** in the **locked v7 layout**, with **60% rounding up to 4** and **Ex‑display** ticked for mattresses.

## Deploy (Render)

1. Create a new **Web Service** on [Render](https://render.com).
2. Connect this repo/folder. Use the default `Dockerfile`.
3. Set **Port** = 8000.
4. Once deployed, open the URL on your phone.

## Deploy (Railway)

1. Create a new project, choose **Deploy from GitHub** or upload this folder.
2. Add a **Service** with the provided `Dockerfile`.
3. Set `PORT=8000` if needed.

## Local (Docker)

```bash
docker build -t dreams-tickets .
docker run -p 8000:8000 dreams-tickets
```

Open http://localhost:8000 on your phone (same Wi‑Fi), or expose via ngrok.

## Notes

- Requires network access to dreams.co.uk to fetch prices.
- Uses Tesseract OCR; quality improves with sharp, straight photos.
- The **rounding** and **layout** are **locked** to your spec.
