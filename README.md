# Banque Misr Virtual Assistant

An enterprise virtual-assistant prototype for a retail bank. A Flowise chatflow answers customer questions about accounts, cards and banking services, and the app wraps it in a branded interface served with Streamlit.

## Contents

- `app.py` — Streamlit app that embeds the Flowise chat widget
- `app_branded.py` — branded Streamlit UI variant (team demo build)
- `flask_ui.py` — standalone Flask version with a custom HTML/CSS front end
- `requirements.txt` — dependencies

## Stack

Python · Flowise · LLM · Streamlit · Flask

## Run

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Configure

The chatflow ID in `app.py` and `flask_ui.py` points to a Flowise Cloud flow. Replace it with the ID of your own chatflow to run this against your knowledge base.
