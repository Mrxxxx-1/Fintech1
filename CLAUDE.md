# Mindset-First FinTech & Investing — Course Site

Public MkDocs Material site (deployed to GitHub Pages at https://mrxxxx-1.github.io/Fintech1/) for a 16-session, 1-hour-per-session FinTech course for high school students with no finance background. The course is meant to scale to many future cohorts.

## Layout
- Sessions 1–10: `docs/sessions/NN-slug/lesson.md` + `exercises.md`. Nav is explicit in `mkdocs.yml`.
- **Session 1 is the finished exemplar.** Sessions 2–10 are skeletons with `!!! todo` blocks to replace.
- Sessions 11–16 are free project time, with no per-session pages, milestones or checklists (every student moves at their own pace). The single page `docs/capstone/index.md` holds project ideas for reference only (Portfolio Dashboard, Company Teardown, Start-Early Money App, Crypto vs. Stocks). Students use any tools, AI included; no template, setup steps or Python requirement.
- `docs/resources/` (setup, AI protocol, glossary).
- `instructor/` (outside `docs/`, not built): pacing in `instructor/README.md`; sample answers and lab notes in `instructor/NN-slug.md`; project-sprint notes and grading in `instructor/capstone.md`. The repo is public, so instructors read these as files; they just never appear on the site.

## Less is more (every page)
Students said the site felt too AI-generated. Don't add sections that describe the course itself (format, rhythm, who it's for, agendas, recaps). Only add content students learn from. When unsure, leave it out.

## Writing rules (Lesson pages, Sessions 1–10)
1. **2–4 sentences max** per concept explanation. No walls of text.
2. Wrap every core financial/technical term in `==double equals==` (yellow highlight). Add new terms to `docs/resources/glossary.md`.
3. Follow every concept **immediately** with a valid `mermaid` diagram or a compact Markdown table. Pages are shown on a classroom TV: keep a diagram to at most 5 nodes per row with short labels, so its natural width stays under about 1,100px and labels don't shrink when it fits the page. Text size and diagram scaling live in `docs/stylesheets/extra.css` (TV readability block).
4. Start right after the `# Session N · Title` heading (no "Session at a glance" box). Keep the section order, with plain unnumbered headings: `## Big Ideas` (ends with `### Think About It`) · `## Case Study` (ends with `### Discussion`). Optional `!!! info "Go deeper (optional)"` box at the end. No Lab section (the Exercises page covers it), no teach-back/Explain It Back section, no next-session preview. **Pages are projected to students, so never show class logistics**: no agenda/"Today's Plan" table, no break, no block numbers, no clock times or suggested durations (also in lab notebooks). Pacing lives only in `instructor/README.md`. Durations that are part of a task (3-minute teach-back, 5-minute demo) are fine. The lab is the least important part of a 1-hour session; keep it short.
5. **No student-specific roles anywhere on the site** (no Student A/B, grade levels, or named pairs). Write for any student or group size.
6. Write a short sample answer for every question or prompt (Think About It, Discussion) in `instructor/NN-slug.md`, **never on the site**. Students said the pages felt too AI-generated with answers shown.

## Exercises pages (Sessions 1–10)
Just the title, a one-sentence goal, the "Open the lab in Colab" button and the "Save a copy" line. Everything else lives in the notebook. No starter code, steps, AI prompts, stretch or checklists on the page.

## Student labs (separate public repo)
- Notebooks, data snapshots and Streamlit starters live in the public repo `Mrxxxx-1/fintech-labs` (local checkout: `E:\Fintech1-labs`).
- Notebook style (match the instructor's own Colab): about 5 code cells, each starting `# Cell N: Short Title`, short comments, working code students run and tweak (a commented-out alternative line to try), then one markdown cell with a single closing question in quotes. No markdown explanations, step tables, AI prompts, checklists or teach-backs. Expected outputs and the question's sample answer go in `instructor/NN-slug.md` under `## Lab`.
- Sessions 1–9: Colab notebooks (`notebooks/NN-slug.ipynb`), linked by an "Open the lab in Colab" button on each Exercises page. Session 10: GitHub Codespaces button.
- Labs load data only through `fintech_data.py` (`load_prices`, `load_ohlcv`, `load_table`), which falls back to `data/*.csv` when Yahoo is blocked.

## Checks
- `mkdocs build --strict` must pass (CI runs it).
- Execute every lab notebook top to bottom after changing it, and check the outputs match `instructor/NN-slug.md`.
- Case-study figures (SpaceX/SPCX, Unitree/688836.SS) come from the instructor's plan; mark unverified numbers instead of inventing them.
