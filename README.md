# Mindset-First FinTech & Investing

Public course website (Material for MkDocs, live at https://mrxxxx-1.github.io/Fintech1/) for a 16-session FinTech & investing curriculum for high school students.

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

## Instructor pacing (not shown on the site)

| Time | Block | Lab steps |
|------|-------|-----------|
| 0:00–0:25 | 1 · Concept Intro & Socratic Discussion | |
| 0:25–0:55 | 2 · Anchor Case Teardown | |
| 0:55–1:05 | 3 · Break | |
| 1:05–1:45 | 4 · Guided Python & AI Lab | Describe 10 min · Generate 10 min · Understand 10 min · Stretch 10 min |
| 1:45–2:00 | 5 · Teach-Back & Preview | |

See `CLAUDE.md` for the page-writing rules.

## License

Course content © 2026 Mingrui Xu, licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). You may share and adapt it for non-commercial use with credit, under the same license. See [LICENSE](LICENSE).

Lab code lives in [fintech-labs](https://github.com/Mrxxxx-1/fintech-labs) under the MIT License.
