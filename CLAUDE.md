# Paulo Sabino — portfolio

Static portfolio site (plain HTML/CSS/JS) served by GitHub Pages. Jekyll only copies files; there is no build step for public pages.

## Layout

- `index.html` — homepage with the project grid.
- `work/<slug>/index.html` — one folder per case study (clean URLs like `/work/buraco-pwf/`).
- `about/`, `articles/`, `socials/` — other pages. Nav is: Work `/`, About `/about/`, Articles `/articles/`, Socials `/socials/`. No Contact or Resumé links.
- `css/style.css`, `js/` (`lightbox.js`, `more-projects.js`, `photo-flip.js`).
- `images/projects/<code>/` — case-study images (two-letter codes: `pp`, `pn`, `fm`, `bp`, `br`, `bd`, `bi`). `images/thumbs/` — homepage/suggestion thumbnails.
- `_templates/project-template.html` — starting point for new case studies (folders starting with `_` are never published).
- `private/` and `.env` are git-ignored: unencrypted sources for password-protected pages and the StatiCrypt password. Never commit them. `scripts/build-private.py` builds them.
- `_config.yml` `exclude` keeps `scripts`, `private`, `README.md` and `CLAUDE.md` off the live site.

## Working on the site

- Pages use root-absolute paths (`/css/style.css`), so preview with a local server: `python3 -m http.server`, not by opening files directly.
- New case study: copy `_templates/project-template.html` to `work/<slug>/index.html`, add the project to the `PROJECTS` list in `js/more-projects.js`, and add its card to `index.html`.
- Commit messages: short imperative sentence describing the visible change (e.g. "Add the Braspag IoT case study").

## Content rules

- **NDA:** never name clients or projects from work done under the Kokku Games or Globant contracts. Describe it generically ("a AAA studio", "a new console/PC game"). Scrub these names when copying from a CV, Figma or the old portfolio, and flag other likely-NDA details before publishing. Gazeus work (e.g. Buraco: Play with Friends) is cleared to name.
- **Buraco persona research (`/work/buraco-personas/`):** the source decks name real interviewees. Never publish participant names or individual details; show only cluster-level findings and the composite personas. STBL was built by the Gazeus team, so never credit it to Paulo alone.
- **Fashion Match:** no Google Play badge, and its UX deliverables stay unlinked (they contain sensitive user data). Never suggest linking or publishing them.
- The two tech talks on `/articles/` are intentionally unlinked.
- Dates are settled: Buraco: Play with Friends is 2020 (the persona research that followed is early 2021), Fashion Match is 2022, even where the old Adobe Portfolio says otherwise. Don't raise it again.
- Case-study copy should sound like Paulo, not generic AI copy: be specific about decisions and tradeoffs, clear about what Paulo did vs. the team, and honest about outcomes (say when a result is unknown; never invent numbers).

## Media

- Paulo re-exports videos and images himself. Give export settings and verify the result; don't script changes to media files, and ask before overwriting any.
- Video spec that works (HandBrake): exactly 2× the on-page display size, same aspect; H.264 MP4, constant framerate as source, Constant Quality RF 20, preset Slow, profile High; Web Optimized on; all audio removed (videos autoplay muted and loop). HandBrake resets settings when a new source opens, so use a saved preset and check the Summary tab before encoding.
- Verify exports with `mdls` (pixel size, codecs, no audio track) and check `moov` comes before `mdat`.

## Deferred work (don't start unprompted; raise when relevant)

- NDA case-study page: only the source in `private/` exists. It needs the current nav, the back-to-top button, a decision between `/nda-project.html` and `/work/nda/` (the build script writes to the site root), a rebuild with the password from `.env`, and re-enabling the commented-out NDA card in `index.html`.
- Homepage filter tabs (apps vs. games): evaluate if the project grid gets crowded when a new project is added.
