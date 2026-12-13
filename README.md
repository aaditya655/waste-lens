# Waste Lens

Take a photo of any item and find out **which bin it goes in for your city**, get **reuse / DIY ideas**, see an estimate of the **CO₂ you save** by sorting it correctly, and keep a running **impact ledger**. A built-in chat assistant can look up bin rules, estimate CO₂, and log items for you.

Works on phone and laptop (responsive web UI, camera-friendly upload).

## Features

- **Photo analysis**: an AI vision model identifies the item and its separate parts (e.g. bottle body, cap, label) and assigns each a material category.
- **City-specific bin rules**: the right bin, color, and a short note per material. Built in: Kathmandu, London, New York, Berlin, Mumbai.
- **Reuse ideas**: DIY suggestions, tailored to the tools you say you have at home.
- **CO₂ estimate**: rough savings per item based on material and weight.
- **Impact ledger**: log items as "sorted" and see your running total.
- **Chat assistant**: ask "Where does the cap go?" or say "I recycled it" to log. The agent uses tools (`get_bin_rule`, `estimate_co2`, `log_item`, `get_impact_summary`).

## Tech stack

- Python 3 + Flask backend
- Anthropic API (vision + tool use)
- Single-file HTML/CSS/JS frontend (`index.html`)
- JSON files for data (no database)

## Project structure

```
waste-lens/
├── app.py            Flask backend and AI agent
├── index.html        The UI
├── rules.json        Bin rules per city and material category
├── co2.json          CO₂ savings factors per material (demo values)
├── requirements.txt  Python dependencies
├── README.md
└── impact.json       Created automatically; stores the impact ledger
```

## Getting started

### Prerequisites

- Python 3.9+
- An Anthropic API key from [console.anthropic.com](https://console.anthropic.com)

### Run locally

```bash
cd waste-lens
pip install -r requirements.txt

# set your key (pick the line for your system)
export ANTHROPIC_API_KEY=sk-ant-...          # macOS / Linux
set ANTHROPIC_API_KEY=sk-ant-...             # Windows cmd
$env:ANTHROPIC_API_KEY="sk-ant-..."          # Windows PowerShell

python app.py
```

Open **http://localhost:5000**. Do not open `index.html` directly; the page needs the Flask backend.

You must start the app from inside the `waste-lens` folder, because the data files are loaded by relative path.

### Run on Replit

1. Create a Python Repl and upload the project files.
2. Add `ANTHROPIC_API_KEY` under **Secrets**.
3. Set the run command to `python app.py` and press **Run**.

### Production

```bash
gunicorn app:app --bind 0.0.0.0:$PORT
```

The app reads the `PORT` environment variable (default `5000`).

## Configuration

| Setting | Where | Notes |
|---|---|---|
| `ANTHROPIC_API_KEY` | environment variable | Required for analysis and chat |
| `PORT` | environment variable | Optional, default 5000 |
| `MODEL` | top of `app.py` | Change if your key uses a different model |
| `MAX_CONTENT_LENGTH` | `app.py` | Max photo upload size (15 MB) |

Quick check that the key is picked up: visit `/api/health`. It returns `{"ok": true, "api_key_set": true}` when set.

## API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Server status and whether the API key is set |
| GET | `/api/cities` | List of supported cities |
| POST | `/api/analyze` | Analyze a photo. Body: `image` (base64 data URL), `city`, optional `tools` (what you have at home) |
| POST | `/api/log` | Log sorted items. Body: `session`, `city`, `item`, `parts` |
| GET | `/api/impact?session=<id>` | Impact summary for a browser session |
| POST | `/api/agent` | Chat with the assistant (can call the tools above) |

The ledger is stored per browser using a session id (8–64 letters, digits, or dashes).

## Customizing

### Add a city

Open `rules.json`, copy an existing city block, rename it, and edit the values. Every city must include **all** material categories:

`plastic_pet`, `plastic_hdpe`, `plastic_other`, `paper`, `cardboard`, `glass`, `aluminum`, `steel`, `organic`, `textile`, `electronics`, `hazardous`, `general`

Each entry looks like:

```json
"plastic_pet": {
  "bin": "Dry recyclables / scrap dealer",
  "color": "#1f6fd1",
  "note": "Rinse, crush, and give to a kabadiwala or ward collection point."
}
```

### Add or change a material

Add it to `co2.json` (with a `label` and `kg_co2e_saved_per_kg`) and to every city in `rules.json`.

## Limitations

- CO₂ factors in `co2.json` are rough demo numbers, **not audited**.
- Bin rules are simplified examples. Always check your local authority's current guidance.
- Item and weight detection from a photo is an estimate.
- The ledger is a local JSON file, which is fine for a demo but not for many users or multiple servers.

## Troubleshooting

| Problem | Fix |
|---|---|
| Red banner: "ANTHROPIC_API_KEY is not set" | Set the key and restart the server |
| Model / 404 error from the API | Change `MODEL` in `app.py` to one your key can access |
| `FileNotFoundError: rules.json` | Run `python app.py` from inside the `waste-lens` folder |
| Blank page or failed requests | Use `http://localhost:5000`, not the HTML file directly |
| Photo rejected | Keep it under 15 MB |
