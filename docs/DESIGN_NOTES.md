# Design Notes — BaguioGo

## 1. Target Audience
BaguioGo is designed for first-time and returning visitors planning a trip to Baguio City who want to avoid peak-hour congestion and rushed itineraries. It is especially helpful for students, families, and casual travelers who value clear pacing, practical packing reminders, and calm sightseeing windows.

## 2. Persuasive Goal & Elements Used
The persuasive goal is to encourage visitors to plan calmer, better-timed trips in Baguio City rather than chasing crowded peak-hour stops. To support this goal without pressure tactics, the site uses: (a) a clear visitor benefit statement on the homepage hero, (b) action-oriented call-to-action links on multiple pages (`index.html`, `destinations.html`, `monitoring.html`, `planner.html`), and (c) a step-by-step guide and checklist on `travel-guide.html`.

## 3. Accessibility Self-Check (4 POUR Findings)
- **Perceivable:** On `index.html` and `destinations.html`, low-contrast muted text or unlabeled visuals could make reading harder; fixed by setting body text to `16px`, using high-contrast sage green, beige, and dark brown pairings (all above `4.5:1`), adding `alt` text on images, and pairing the bar chart on `monitoring.html` with a data table.
- **Operable:** On interactive links, buttons, and form controls across all seven pages, keyboard users needed clear focus indicators; fixed by adding `:focus-visible` outlines and underlining links so they are recognizable without relying on color alone.
- **Understandable:** On `pages/planner.html`, missing or unclear field expectations could confuse users; fixed by pairing every input with a `<label>`, visible format hints, and HTML5 validation attributes (`required`, `type="email"`, `minlength`, `min`), plus marking the active page in navigation.
- **Robust:** Across all seven `.html` pages, standard semantic HTML5 elements (`header`, `nav`, `main`, `section`, `article`, `footer`, `table`) and a single external stylesheet (`css/style.css`) with zero external UI frameworks were used so pages render predictably across screen sizes.

## 4. Two Design Trade-Offs
- **Custom SVG Illustrations vs. External Photo Galleries:** I chose lightweight local SVG illustrations and a single external stylesheet instead of heavy external image galleries or third-party map libraries. I gave up photographic realism, which improved load speed, offline reliability, and folder portability.
- **Pure HTML5/CSS3 Structure vs. Complex Dynamic Scripts:** I chose clean HTML5 and CSS3 (with no third-party JS frameworks) so every page works reliably without script dependencies. I gave up live backend submission or dynamic map widgets, which improved maintainability and clarity during evaluation.

## 5. Ethical Consideration
All crowd index numbers on `pages/monitoring.html` are clearly labeled as demonstration planning estimates rather than live official traffic feeds, and no personal visitor data is collected or transmitted by the static form.

## 6. Credits
- Custom SVG illustrations (`images/*.svg`), audio file (`media/baguio-morning-chime.wav`), HTML, and CSS authored by Rhon Vincent Madagsen for BaguioGo.
- External reference links point to the City Government of Baguio (`https://www.baguio.gov.ph`) and OpenStreetMap (`https://www.openstreetmap.org`).


## Pre-Submission Verification
- Verified all 7 HTML pages, shared CSS, SVG assets, audio file, and responsive breakpoints on December 10, 2026.
