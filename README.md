# Research Paper Summarizer

Modern Flask interface for abstractive research-paper summarization powered by `facebook/bart-large-cnn`. Paste any academic section (≥ 50 words) to receive a synthesis plus helpful stats, or hit the JSON API for automation.

> **Heads-up:** the first run downloads ~1.6 GB of model weights; make sure you have a stable connection and at least 4 GB of free RAM.

---

## 1. Prerequisites

- Python 3.10 or newer
- Git
- Windows, macOS, or Linux with internet access
- Optional GPU drivers if you plan to use PyTorch with CUDA

---

## 2. Getting Started

All project files live in the `NLP/` directory. After cloning, drop into that folder and follow the steps below.

```bash
# Clone your fork (or this repo) and enter the app directory
git clone <YOUR_REPO_URL>.git
cd NLP-Project/NLP

# Create and activate a virtual environment
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

# Install dependencies
python -m pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
```

### Run the development server

```bash
python app.py
```

Visit `http://localhost:5000` to use the UI. Keep the terminal open—the model stays in memory until you stop the process (`Ctrl+C`).

---

## 3. Project Structure

```
NLP-Project/
└── NLP/
    ├── app.py                # Flask app + summarization logic
    ├── requirements.txt      # Python dependencies
    ├── README.md             # This guide
    ├── templates/
    │   ├── index.html        # Landing page
    │   └── results.html      # Summary output view
    └── static/
        └── style.css         # Dark minimal theme
```

---

## 4. Usage

### Web UI
1. Paste ≥ 50 words of well-formed research prose.
2. Watch the live word counter; the button unlocks automatically.
3. Copy the generated summary or reveal the original text for comparison.

### REST API

```bash
curl -X POST http://localhost:5000/api/summarize \
     -H "Content-Type: application/json" \
     -d "{\"text\": \"Your research paper text here...\"}"
```

Response:

```json
{
  "summary": "Generated summary text...",
  "original_words": 1250,
  "summary_words": 185,
  "compression_ratio": 85.2
}
```

---

## 5. Configuration Tips

- Tune summary length by editing `max_length` / `min_length` inside `app.py`.
- Set `app.run(debug=True, host='0.0.0.0', port=5000)` to a different port if `5000` is occupied.
- For air‑gapped environments, pre-download the Hugging Face model on a connected machine and copy the `~/.cache/huggingface` directory.

---

## 6. Troubleshooting

| Issue | Fix |
| --- | --- |
| **Model download takes forever** | Verify network speed; downloads only once. |
| **Out-of-memory / crash** | Lower `max_length`, close other apps, or run on a machine with ≥8 GB RAM. |
| **`ModuleNotFoundError`** | Activate your virtualenv and re-run `pip install -r requirements.txt`. |
| **`OSError: [Errno 98] Address already in use`** | Change the port in `app.py` or stop other Flask processes. |
| **GPU not used** | Install the appropriate CUDA-enabled PyTorch wheel from pytorch.org. |

---

## 7. Contributing / Publishing

1. Fork the repo on GitHub.
2. Create a feature branch: `git checkout -b feature/my-change`.
3. Make edits inside `NLP/`, keep formatting/linters satisfied.
4. `git add .` (the provided `.gitignore` skips venvs, caches, etc.).
5. `git commit -m "Describe your change"` and push.
6. Open a pull request.

Happy summarizing!
