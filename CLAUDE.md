# Mindset-First FinTech & Investing — Course Site

Public MkDocs Material site (deployed to GitHub Pages at https://mrxxxx-1.github.io/Fintech1/) for a 16-session FinTech course (1-hour sessions, taught two per meeting, so 8 two-hour meetings) for high school students with no finance background. The course is meant to scale to many future cohorts.

**Student background:** no finance knowledge assumed, but every student has at least some coding background (the level varies: some do competitive programming such as USACO, others robotics/hardware). Don't teach basic Python syntax or treat students as first-time coders; labs can ask them to write real code. Keep student details like these off the site (writing rule 5).

## Layout
- Sessions 1–10: `docs/sessions/NN-slug/lesson.md`. Only the even sessions (2, 4, 6, 8, 10) also have `exercises.md`: one lab per meeting, at the end. Nav is explicit in `mkdocs.yml` (odd sessions link straight to the lesson).
- **All of Sessions 1–10 are written.** Session 1 is the exemplar to match when editing.
- Sessions 11–16 are free project time, with no per-session pages, milestones or checklists (every student moves at their own pace). `docs/capstone/index.md` holds project ideas for reference only (Portfolio Dashboard, Company Teardown, Start-Early Money App, Crypto vs. Stocks). Students use any tools, AI included; no Python requirement. Each project is a public repo in the course GitHub organization `Mindset-Fintech`, created by GitHub Classroom from a README-only template (like CSCI-526); `docs/capstone/repo.md` (Your Project Repo) walks students through getting the repo, committing, the README and the live link. Organization setup, the template and profile README sources (`instructor/github/`) and grading are in `instructor/capstone.md`.
- `docs/resources/` (setup, AI protocol, glossary).
- `instructor/` (outside `docs/`, not built): pacing in `instructor/README.md`; sample answers in `instructor/NN-slug.md`; lab solutions and expected outputs in `instructor/labs.md`; project-sprint notes and grading in `instructor/capstone.md`. The repo is public, so instructors read these as files; they just never appear on the site.

## Less is more (every page)
Students said the site felt too AI-generated. Don't add sections that describe the course itself (format, rhythm, who it's for, agendas, recaps). Only add content students learn from. When unsure, leave it out.

## Writing rules (Lesson pages, Sessions 1–10)
1. **2–4 sentences max** per concept explanation. No walls of text.
2. Wrap every core financial/technical term in `==double equals==` (yellow highlight). Add new terms to `docs/resources/glossary.md`.
3. Follow every concept **immediately** with a valid `mermaid` diagram or a compact Markdown table. Pages are shown on a classroom TV: keep a diagram to at most 5 nodes per row with short labels, so its natural width stays under about 1,100px and labels don't shrink when it fits the page. Text size and diagram scaling live in `docs/stylesheets/extra.css` (TV readability block).
4. Start right after the `# Session N · Title` heading (no "Session at a glance" box). Keep the section order, with plain unnumbered headings: `## Big Ideas` (ends with `### Think About It`) · `## Case Study` (ends with `### Discussion`). No Go deeper box on lesson pages (see Exercises pages). No Lab section (the Exercises page covers it), no teach-back/Explain It Back section, no next-session preview. **Pages are projected to students, so never show class logistics**: no agenda/"Today's Plan" table, no break, no block numbers, no clock times or suggested durations (also in lab notebooks). Pacing lives only in `instructor/README.md`. Durations that are part of a task (3-minute teach-back, 5-minute demo) are fine. The lab closes each two-session meeting.
5. **No student-specific roles anywhere on the site** (no Student A/B, grade levels, or named pairs). Write for any student or group size.
6. Write a short sample answer for every question or prompt (Think About It, Discussion) in `instructor/NN-slug.md`, **never on the site**. Students said the pages felt too AI-generated with answers shown.

## Exercises pages (Sessions 2, 4, 6, 8, 10)
Just the title, a one-sentence goal, the "Open the lab in Colab" button and the "Save a copy" line. Everything else lives in the notebook. No starter code, steps, AI prompts, stretch or checklists on the page. Optional materials follow the same rhythm: at most one `!!! info "Go deeper (optional)"` box per meeting (a video or reading for home, with one or two questions), at the end of that meeting's Exercises page. Its sample answer goes in `instructor/labs.md` under that lab.

## Student labs (separate public repo)
- Notebooks, data snapshots and Streamlit starters live in the public repo `Mrxxxx-1/fintech-labs` (local checkout: `../fintech-labs`, next to this repo).
- Labs 1–4: Colab notebooks `notebooks/labN-slug.ipynb` (Lab 1 ledger + market-cap ranking on Session 2, Lab 2 compounding on Session 4, Lab 3 crypto volatility on Session 6, Lab 4 drawdowns on Session 8). Lab 5 is the Streamlit app on Session 10 via GitHub Codespaces (`apps/10-explorer/`).
- Notebook style (match the instructor's own Colab): about 6 code cells, each starting `# Cell N: Short Title`, short comments, no markdown explanations, step tables, AI prompts, checklists or teach-backs. Students write the core code: one or two `# TODO` cells with a short spec in comments, each followed by a `Test It` cell of `assert`s with friendly messages that ends `print("All tests passed!")`. Then ready-made cells that use their code (charts, a commented-out line to tweak), a `Your Turn` cell (open task, blank), and one markdown cell with a single closing question in quotes.
- Solutions for every TODO and Your Turn, expected outputs and the closing question's sample answer go in `instructor/labs.md`. The generator script is not in the repo; edit notebooks directly.
- Labs load data only through `fintech_data.py` (`load_prices`, `load_ohlcv`, `load_table`), which falls back to `data/*.csv` when Yahoo is blocked.

## Checks
- `mkdocs build --strict` must pass (CI runs it).
- After changing a notebook, run it twice: as shipped (it must stop at the first test cell with the friendly assert message) and with the solutions from `instructor/labs.md` filled in (all cells pass, outputs match `labs.md`).
- Case-study figures (SpaceX/SPCX, Unitree/688836.SS) come from the instructor's plan; mark unverified numbers instead of inventing them.
