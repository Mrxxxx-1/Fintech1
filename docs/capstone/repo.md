# Your Project Repo

Your project lives in its own public repo in the course's GitHub organization, [Mindset-Fintech](https://github.com/Mindset-Fintech){ target="_blank" }, next to every other student's project. It's what you'll show people after the course, so treat the README as the front door.

```mermaid
flowchart LR
    A["Accept<br/>the invite"] --> B["Build and<br/>commit"]
    B --> C["Write the<br/>README"]
    C --> D["Put it<br/>online"]
    D --> E["Fork it<br/>to keep"]
```

## Get Your Repo

1. Open the invite link from your instructor and sign in to GitHub. Working in a group? One person creates the team and the others join it.
2. GitHub creates a repo named `2027-<your username or team>` with a README to fill in. In **Settings → General**, rename it to the year plus your project, like `2027-crypto-vs-stocks`.
3. Open it to work:

| Way to work | How | Good for |
|-------------|-----|----------|
| Codespace | **Code → Codespaces → Create codespace** | Streamlit apps and notebooks, same as Session 10 |
| Browser editor | Press `.` on the repo page | Quick README and text edits |
| Your own computer | `git clone` the repo | If you already use Git locally |

Building on your Session 10 app? Copy `app.py` out of that Codespace into your new repo.

## Build and Commit

Commit small and often, each with a message that says what changed. Your commit history is part of what people see, so it should read like a log of the project.

| Weak message | Clear message |
|--------------|---------------|
| "update" | "Add drawdown table for BTC and SPY" |
| "fix" | "Fix date filter skipping weekends" |
| "stuff" | "Write the README answer section" |

Working in a group: pull before you start (`git pull`, or **Sync** in a Codespace) and push when you stop, so you don't overwrite each other.

| Put in the repo | Keep out of the repo |
|-----------------|----------------------|
| `README.md` and `screenshot.png` | API keys, passwords, `.env` files |
| Your app or notebook | Files over 50 MB (GitHub refuses anything over 100 MB) |
| `requirements.txt` listing your packages | Your full name, school, or anything personal |
| Small data files in `data/` | |

## Write the README

Someone who only reads your README should come away knowing your question and your answer. The template already has these sections; replace every placeholder.

| Your README needs | Why |
|-------------------|-----|
| The question | It's the first thing a visitor reads |
| A live link | People click before they read code |
| A screenshot | Shows the result even if the link breaks |
| The answer, with a number | Shows the project did its job |

## Put It Online

| You built | Get a live link from |
|-----------|----------------------|
| A Streamlit app | [Streamlit Community Cloud](https://share.streamlit.io){ target="_blank" }: sign in with GitHub, **Create app**, pick your repo and `app.py`. It needs `requirements.txt`. |
| A web page | **Settings → Pages**, deploy from the `main` branch. Your page needs an `index.html`. |
| A notebook | An "Open in Colab" badge at the top of your README (below) |

```markdown
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Mindset-Fintech/2027-your-repo/blob/main/your-notebook.ipynb)
```

Open your live link in a private browser window before you share it, to check it works for someone who isn't signed in.

## Keep It

When you finish, click **Fork** on your repo to copy it to your own profile. The course keeps the original in the organization, read-only, and your fork is yours to keep improving or pin on your profile.
