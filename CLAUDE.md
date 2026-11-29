# Mindset-First FinTech & Investing — Course Site

Public MkDocs Material site (deployed to GitHub Pages at https://mrxxxx-1.github.io/Fintech1/) for a 16-session, 2-hour-per-session FinTech course for high school students with no finance background. The course is meant to scale to many future cohorts.

## Layout
- `docs/sessions/NN-slug/lesson.md` + `exercises.md` for each session; nav is explicit in `mkdocs.yml`.
- **Session 1 is the finished exemplar.** Sessions 2–16 are skeletons with `!!! todo` blocks to replace.
- `docs/capstone/`, `docs/resources/` (setup, AI protocol, glossary).

## Writing rules (every Lesson page)
1. **2–4 sentences max** per concept explanation. No walls of text.
2. Wrap every core financial/technical term in `==double equals==` (yellow highlight). Add new terms to `docs/resources/glossary.md`.
3. Follow every concept **immediately** with a valid `mermaid` diagram or a compact Markdown table.
4. Keep the fixed block order: 1 Concept Intro & Socratic · 2 Anchor Case Teardown · 3 Break · 4 Guided Python & AI Lab · 5 Teach-Back & Preview. **Never show clock times or suggested durations on student-facing pages or lab notebooks** (pages are projected to students). Pacing lives only in the README's instructor section. Durations that are part of a task (3-minute teach-back, 15-minute defense) are fine.
5. **No student-specific roles anywhere on the site** (no Student A/B, grade levels, or named pairs). Write for any student or group size. The capstone may describe two *workstreams* (Interface & story / Data & math), never assigned people. Teach-back prompts are a pool any student picks from.
6. Every question or prompt pool (Socratic questions, discussion prompts, teach-back prompts) is followed by a collapsed `??? success "Sample answers"` block with a short model answer for each.

## Exercises pages
Every one has a **Describe → Generate → Understand** challenge: plain-English `# DESCRIBE` comments first, then the AI prompt template, then a variable table students explain aloud. Put a tested reference solution in a collapsed `??? success` block.

## Student labs (separate public repo)
- Starter notebooks, data snapshots and Streamlit starters live in the public repo `Mrxxxx-1/fintech-labs` (local checkout: `E:\Fintech1-labs`). Reference solutions live on this site (it is public, and students may see them); keep the labs repo to starters only.
- Sessions 1–9: Colab notebooks (`notebooks/NN-slug.ipynb`), linked by an "Open the lab in Colab" button on each Exercises page. Sessions 10–16: GitHub Codespaces button.
- Labs load data only through `fintech_data.py` (`load_prices`, `load_ohlcv`, `load_table`), which falls back to `data/*.csv` when Yahoo is blocked.

## Checks
- `mkdocs build --strict` must pass (CI runs it).
- Run any Python in reference solutions before committing. Execute lab notebooks' starter cells after changing them.
- Case-study figures (SpaceX/SPCX, Unitree/688836.SS) come from the instructor's plan; mark unverified numbers instead of inventing them.
