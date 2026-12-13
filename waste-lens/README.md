# Waste Lens

Photo of an item -> right bin for your city, reuse ideas, CO2 estimate, an impact ledger, and a chat assistant that can look up bin rules and log items.

## Run locally
```
pip install -r requirements.txt
export ANTHROPIC_API_KEY=sk-ant-...      # Windows: set ANTHROPIC_API_KEY=...
python app.py
```
Open http://localhost:5000 (not the HTML file directly).

## Replit
Add `ANTHROPIC_API_KEY` under Secrets, then press Run (`python app.py`).

## Files
- `app.py` Flask backend (`/api/analyze`, `/api/agent`, `/api/log`, `/api/impact`)
- `index.html` the UI
- `rules.json` bins per city (Kathmandu, London, New York, Berlin, Mumbai). Add cities by copying one block. Every city needs all categories.
- `co2.json` demo CO2 factors per category (not audited)
- `impact.json` created automatically; stores the per-browser ledger

The model is set by `MODEL` in `app.py`.
