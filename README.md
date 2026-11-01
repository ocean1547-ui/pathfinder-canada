# PathFinder Canada (working title)

A single-page tool for Canadian high school students choosing a university path.

Two ways in:
- **I know my major** — pick a major and get a report: top-3 short answer, signal-light comparison against your own Grade 12 average, school cards, deadline timeline.
- **I know my dream job** — pick a job and walk the pathway backwards (high school → degree → qualification → job), then into the connected major's school report.

First release covers **Criminology** (8 universities) and four connected jobs (Police Officer, Detective, Crown Prosecutor, Probation Officer). Other majors/jobs show as "Coming soon".

All figures come from official university and government pages, verified for the Fall 2027 cycle. Anything that could not be confirmed is shown as "Not available yet" — never guessed.

Static site: a single `index.html` (data lives in JS objects at the top of the script — add a major by adding an object). Deployed via GitHub Pages.

Deliberately separate from EduReport (Korean study-abroad / immigration B2B): this one is for Canadian domestic students, in English.
