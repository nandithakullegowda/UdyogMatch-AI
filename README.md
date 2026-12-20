# UdyogMatch AI — Karnataka MSME & Export Intelligence Platform
Built for the **AI for Economic Growth Build-a-thon** (Growth Teams × Secure AI Futures Lab).

## What It Does
1. **Hinglish Requirement Parser & Factory Matcher:** Converts unstructured English, Hindi, and Hinglish buyer queries into structured manufacturing specs, runs automated unit-economics self-checks, and matches Karnataka MSMEs by capacity, MOQ, and compliance.
2. **Quote Normalizer & Trust Scorer:** Parses PDF quotations, flags missing GST fields, and scores manufacturers across GST, Udyam, FSSAI, and export readiness.
3. **Policy & Shovel-Ready FTA Co-Pilot (Track 2 Knowledge Product):** Surfaces underutilized Free Trade Agreement tariff preferences (India-Japan CEPA, India-UAE CEPA, India-Australia ECTA) with exact Rules-of-Origin fixes cited to GTRI & DGFT.
4. **Policymaker / DIC Supply-Gap Brief (Track 1 Analytical Tool):** Aggregates unmet buyer demand and SME friction points across Karnataka districts into actionable interventions for District Industries Centres (DICs).

## Run Locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Deploy Live (1-Click Streamlit Community Cloud)
1. Upload `app.py`, `requirements.txt`, and `README.md` to a public GitHub repository.
2. Go to [share.streamlit.io](https://share.streamlit.io/), connect your GitHub repo, select `app.py`, and click **Deploy** to get your shareable submission URL.
