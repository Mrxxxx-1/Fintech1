# Sessions 11–16 · Project Sprint: Instructor Notes

Not published on the site. Students build one project of their choice; the [Final Project](../docs/capstone/index.md) page lists ideas for reference. Each student moves at their own pace, so there are no fixed per-session milestones.

## GitHub organization

Every project is a public repo in the course organization, [Mindset-Fintech](https://github.com/Mindset-Fintech), set up like CSCI-526: GitHub Classroom creates one repo per student or team, and the organization's profile page lists every cohort's projects. The files to copy in are in [github/](github/).

**Once, before the first cohort** (steps 1–3 are done)

1. Create the free organization at [github.com/organizations/new](https://github.com/organizations/new). Member base permission should be Read (the default).
2. Create a public repo `project-template` from [github/project-template/README.md](github/project-template/README.md), and tick **Template repository** in its settings.
3. Create a public repo named `.github` with [github/org-profile/README.md](github/org-profile/README.md) saved as `profile/README.md`. This is the organization's front page.
4. Create a classroom at [classroom.github.com](https://classroom.github.com) and link it to the organization.

**Each cohort (before Session 11)**

1. In the classroom, create an assignment: individual or group, public repos, template `Mindset-Fintech/project-template`, and the year as the repo prefix, such as `2027`. Turn on **Grant students admin access**, so they can turn on GitHub Pages and connect Streamlit.
2. Share the invite link. Repos appear as `2027-<username or team>`. Students rename theirs to keep the prefix and add the project, such as `2027-crypto-vs-stocks`.
3. If Streamlit Community Cloud can't see an organization repo, approve Streamlit in the organization's Settings → Third-party access.

**At the end**

1. Check each README has the question, a live link, a screenshot and the answer.
2. Add the year's projects to the organization's profile README (`.github` repo, `profile/README.md`) as a `## 2027` section with a table: Project (repo link) | The question | Live demo. Remove the "Projects are listed here by year" line the first time.
3. Ask students to fork their repo to their own profile, then archive the cohort's repos (Settings → Archive) so they stay up but read-only.

**Privacy.** Students are minors and the repos are public. Usernames that aren't full names, no personal details in repos, and a private repo for any student or parent who asks.

## Running a build session

| Time | What happens |
|------|--------------|
| 0:00–0:50 | Students build; check in with each student or team |
| 0:50–1:00 | Each student shows their progress in one minute |

## Choosing a project

- Students can use any tools, AI included; Python isn't required. The Start-Early Money App needs no data, so it's the easiest pick.
- The Company Teardown is the most writing-heavy; good for students who like the business side.
- Make sure every student has picked a project and accepted the repo invite by the end of Session 11.

## Assessment

| Evaluation area | Weight | Focus |
|-----------------|--------|-------|
| Classroom participation & labs | TBD | Discussion engagement, weekly notebook exercises |
| Case study insights | TBD | Explaining SpaceX, Unitree, Stripe business models & valuation |
| Project | TBD | A public repo whose README answers its question with real data, a live link and a screenshot |
| Final demo | TBD | Clear 5-minute demo + Q&A in the last session |

The source plan's assessment weights didn't survive extraction. Add the percentages here.

## Sample showcase questions

1. Why did Unitree's stock surge on day one, and what are the risks of buying at a very high P/E multiple?
2. How does Starlink's recurring revenue model support SpaceX's long-term valuation?
3. Why is compounding over 30 years more powerful than trying to time the market?
