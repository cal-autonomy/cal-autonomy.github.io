Visit **[cal-robotics.github.io](https://cal-robotics.github.io)** 🚀

# Controls and Autonomy Lab (CAL) website

Live site: **https://cal-robotics.github.io**

Built with the [Lab Website Template](https://github.com/greenelab/lab-website-template) (Jekyll) and hosted on GitHub Pages.
Every push to `main` rebuilds the site automatically (about 2–3 minutes); see the **Actions** tab.

## Common edits

| To change… | Edit this |
|---|---|
| News (home page and News page) | `_data/news.yaml` — add a new entry at the **top** (`date: YYYY-MM`, `text:` in Markdown) |
| Publications | `_data/publications.yaml` — add to the top of the right section; optional `links` become buttons |
| Team members | one file per person in `_members/` (copy an existing one) |
| Member photos | put a square photo in `images/team/<file-name>.jpg` matching the member file name (e.g. `adam-hallmark.md` → `images/team/adam-hallmark.jpg`), about 400×400 px |
| Moving someone to Alumni | add `group: alum` to their member file and update `description` |
| Research, Facility, Openings, Resources pages | `research/index.md`, `facility/index.md`, `openings/index.md`, `resources/index.md` |
| Home page text | `index.md` |
| Site title, links in the footer | `_config.yaml` |
| Colors | `_styles/-theme.scss` (`--primary`) |
| Lab logo in the header | add `images/logo.png` (or `.svg`) |

You can edit any file directly on GitHub (open the file → pencil icon → *Commit changes*).
Students: please open a pull request instead of committing to `main`, so changes can be reviewed.

## Member file example

```yaml
---
name: Jane Doe
image: images/team/jane-doe.jpg
role: phd            # principal-investigator | phd | masters | undergrad
description: Ph.D. Student (since 2027)
links:
  email: jdoe@crimson.ua.edu
  github: janedoe
---

- **Joined:** 2027
- **Education:** B.S., Some University, 2026
```

## Custom domain (optional)

Buy a domain, add a `CNAME` record pointing to `cal-robotics.github.io`, then set it under **Settings → Pages → Custom domain**.
