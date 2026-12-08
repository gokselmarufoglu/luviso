# Luviso: Event Photo Delivery with Face Search

**[luviso.co](https://luviso.co)** · Independent product, 2025 – present

Luviso is a white-label platform for photography studios and event organizers. After an event, the studio uploads its photos. A guest scans the QR code at the venue, takes or picks one selfie, and gets only the photos they appear in. They don't download an app or create an account.

> The source code is private because this is a commercial product in pilot. I can walk through the code in an interview or share it with a reviewer on request.

<!-- IMAGE: guest flow screenshot (selfie upload → results). Use a screenshot that shows NO real guest faces, or blur them. -->

---

## How it works

```
Studio panel ──► bulk photo upload ──► face detection (YuNet)
                                          │
                                          ▼
                                   alignment + embedding (AuraFace, ONNX)
                                          │
                                          ▼
                                   FAISS index per event
                                          │
Guest: QR ──► web page ──► selfie ──► quality check ──► embed ──► search ──► matching photos
```

- **Backend:** Python, FastAPI, ONNX Runtime on CPU, FAISS, JWT auth, rate limiting, scheduled jobs for data expiry
- **Frontend:** Next.js studio dashboard and a mobile-first guest page with the studio's own logo and colour
- **Deployment:** Linux server with systemd services, nginx, automated backups and health checks

## Results

On a hand-verified event of **164 photos**, the matcher found **265 of 269** appearances of the test guests with **zero false matches**.

<!-- IMAGE: perf_k_sweep.png (accuracy/latency sweep). Rename to docs/perf-sweep.png -->

I measured things before deciding on them:

- **Thumbnails** cut the guest's data use for one event from **163 MB to about 27 MB**. That matters on venue Wi-Fi and mobile data.
- **Pinned OpenCV 4.x** after finding that OpenCV 5's `warpAffine` changes face crops enough to shift pair scores by up to 0.022, against a decision margin of about 0.027 around the threshold.

## Decisions I'm glad I made

**Licence-clean models, at a measured cost.** The most accurate open face models (InsightFace buffalo_l and antelopev2, LVFace, AdaFace) ship weights for non-commercial research only. I switched from MTCNN + FaceNet to **YuNet (MIT)** for detection and **AuraFace (Apache 2.0)** for embeddings, so the product can legally be sold. On the test event this costs **4 photos out of 269**. The switch also removed about 2 GB of PyTorch dependencies.

**Privacy by design.**
- Guest selfies are used for the search and never stored.
- Event photos and face data are deleted automatically after seven days.
- Biometric data never goes into version control.
- Guests who arrive before the photos are ready are asked for an email address, not a face embedding, so no biometric data is kept just to send a notification.

**The guest never installs anything.** The path is QR → web page → selfie, not QR → app store → install → find event. I tested opening the front camera directly on real phones. It removed the option to pick an existing photo from the gallery, which often matches better than a rushed selfie, so I reverted it.

**Design for the most common screen.** Guests usually scan the QR on the night of the event, before the studio has uploaded anything. So the "photos aren't ready yet" state is designed as the most-seen screen: there the guest can upload their own shots or leave an email to be notified.

## Status

Live at luviso.co. A pilot with a photography studio is in preparation.

The first prototype was built during my internship at Monocube Studio (summer 2025). Since then I have continued it on my own as Luviso.

---

**Göksel Marufoğlu** · [LinkedIn](https://www.linkedin.com/in/gokselmarufoglu) · [GitHub](https://github.com/gokselmarufoglu)
