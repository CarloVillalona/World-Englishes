# PHDENG 3316 World Englishes

Class site for PHDENG 3316 World Englishes, a doctoral seminar in the Graduate School of Education, University of Perpetual Help System DALTA – Las Piñas Campus, 2nd Semester AY 2026–2027.

Live at https://carlovillalona.github.io/World-Englishes/

Maintained by Carlo S. Villalona, LPT, PhD.

## What's here

- `index.html`: the course site (about, professor, start here, the month-long calendar, modules, grading, policies, readings, further reading, research tools, consultation)
- `tasks.html`: task prompts and analytic rubrics for Tasks 1–6, the proposal checkpoint, the research paper, the colloquium, peer review and the examination essays
- `scores.html`: My Scores. Students enter their student number and private access code to see their own scores, feedback and running grades. It reads a private Google Sheets gradebook through an Apps Script web app; paste the web app URL into `var API` in this file.
- `assets/`: banner images (full size and mobile), professor portrait, and `season.js` (seasonal greetings, off after 6 February 2027)
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Dates

The course runs over one month, so every deadline is given as "Day N", counted from Live Session 1 (Day 1). Once the date of Session 1 is set, type it into `var COURSE_START = 'YYYY-MM-DD';` near the end of `index.html` and `tasks.html`, and every "Day N" on the site shows its real date.

## Publishing

Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`.

Answer keys, the assessment pack and the gradebook stay in Google Drive and are never added to this public repository.
