# Mindset-First FinTech & Investing

Private course website (Material for MkDocs) for a 16-session FinTech & investing curriculum for high school students.

## Run locally

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
mkdocs serve
```

Open http://127.0.0.1:8000.

## Build

```powershell
mkdocs build --strict
```

Output goes to `site/` (git-ignored).

## Structure

```
docs/
  index.md                 Course overview, schedule, roles
  sessions/NN-slug/        lesson.md + exercises.md per session
  capstone/                Capstone sprint overview
  resources/               Setup guide, AI lab protocol, glossary
mkdocs.yml                 Theme, extensions, navigation
requirements.txt           Site dependencies
requirements-labs.txt      Student lab dependencies
```

See `CLAUDE.md` for the page-writing rules.
