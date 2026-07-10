# Prompt — Session: Tracks & Venue Sections

## Task

Add two new sections to the DevConf2026 landing page (`index.html` / `style.css`), positioned after the pricing/card section and before the footer section.

## Sections requested

1. **Conference Tracks & Themes** — covering:
   - Low-level systems and OS development
   - Cybersecurity live CTFs
   - Deep dives into object-oriented principles
   - Python automation
   - C++ performance optimization
   - AI & machine learning

2. **Venue and Location details**

## Constraints

- Do not change any existing code — additions only.
- Use only HTML and CSS — no JavaScript.
- Mark the start and end of new code with comments, in both files:
  - HTML: `<!-- Session Start -->` / `<!-- Session End -->`
  - CSS: `/* Session Start */` / `/* Session End */`

## Original request (verbatim)

> i have built this website. i want to add two more sections after the card section and before the footer section. first one is Conference Tracks & Themes. The tracks and themes can be low level system and os development releated, Cybersecurity live ctfs, Deep dives into object-oriented principles, Python automation, and C++ performance optimization , ai & machine learning. Another section will be venue and location details. don't change my code. implement this without changing anything in my code base also use only html and css nothing else. put a comment where you started writting code and also where you ended. say like "Session Start", "Session End" both in html and css.

## Outcome

- `.tracks-section` — 6-card responsive grid, styled to match existing `.speaker` / `.card-items` cards.
- `.venue-section` — two-column layout (details + Google Maps iframe embed), responsive stack below 900px.
- Both sections wrapped in `Session Start` / `Session End` comments in `index.html` and `style.css`.
- No pre-existing lines in either file were changed.
