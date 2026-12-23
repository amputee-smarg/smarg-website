# SMARG website

The website of the Southwest Michigan Amputee Resource Group, built for GitHub Pages.
GitHub rebuilds the site by itself about a minute after each saved change.

**Never put member names, contact lists or health details in this repository.** Files here can be read by anyone once it is public.

## Common changes

| To change | Edit |
|---|---|
| Meetings and outings | `_data/events.yml` (past events hide themselves) |
| Board members | `_data/board.yml` |
| A blog post | Add a file in `_posts` named `YYYY-MM-DD-short-title.md` |
| RSVP and contact form links | `rsvp_form_url` and `contact_form_url` in `_config.yml` |
| Photos | Add to `assets/img`, using the file names the pages expect |

## Launch checklist

- [ ] Replace placeholder photos, and fill in the missing board bios
- [ ] Add the Google Form links
- [ ] Set `draft: false` in `_config.yml`
- [ ] Confirm email still works after DNS moves off Wix, then point smarg.org here

How GitHub builds this site: https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll
