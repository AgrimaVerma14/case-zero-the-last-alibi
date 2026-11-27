# CASE ZERO: The Last Alibi

An original, browser-based detective mystery game. Investigate a locked-room death, inspect evidence, interview five suspects, connect clues and submit a final accusation.

## Play

Open `index.html` in a modern browser. No installation, API key, account, database or build step is required.

For the best experience, use a desktop browser, although the interface is responsive for mobile screens.

## Features

- Cinematic case-file landing screen
- Eight inspectable evidence items
- Five suspects with individual motives, alibis and interview questions
- Evidence locker and clue collection
- Detective board with clue-pair connection analysis
- Incident timeline
- Final accusation and outcome variations
- Local progress saving with `localStorage`
- Fully playable offline after the initial page load (Google Fonts require internet for the selected typography; system fallbacks are provided)

## Project structure

```text
case-zero-the-last-alibi/
├── index.html
├── style.css
├── script.js
├── README.md
├── LICENSE
└── .gitignore
```

## Tech stack

- HTML5
- CSS3
- Vanilla JavaScript
- Browser localStorage

## Design notes

The case, characters, dialogue and evidence are fictional. The game is a self-contained narrative prototype; clue relationships and the final culprit are authored game logic, not real forensic analysis or AI-generated conclusions.

## Roadmap ideas

- Additional cases with separate save slots
- More branching suspect dialogue
- Drag-and-drop evidence strings on the detective board
- Optional sound design and accessibility settings
- Automated tests for clue logic and save-state handling

## License

MIT. See [LICENSE](LICENSE).
