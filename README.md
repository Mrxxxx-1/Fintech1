# Mindset-First FinTech & Investing

Private course website (Material for MkDocs) for a 16-session FinTech & investing curriculum for high school students.

## Run locally

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
mkdocs serve
```

macOS / Linux (Terminal):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Open http://127.0.0.1:8000.

## Build

With the virtual environment active (any OS):

```bash
mkdocs build --strict
```

Output goes to `site/` (git-ignored).

## Structure

```
docs/
  index.md                 Course overview, schedule, format
  sessions/NN-slug/        lesson.md + exercises.md per session
  capstone/                Capstone sprint overview
  resources/               Setup guide, AI lab protocol, glossary
mkdocs.yml                 Theme, extensions, navigation
requirements.txt           Site dependencies
```

Student lab notebooks, data snapshots and app starters live in the public `fintech-labs` repo.

See `CLAUDE.md` for the page-writing rules.
