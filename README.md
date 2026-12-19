# Adnan Shaikh’s developer profile

A responsive personal profile card built with semantic HTML, embedded CSS, and vanilla JavaScript. The page includes a short bio, three technical skills, and links to GitHub and the portfolio.

## Open locally

Open `index.html` in a modern browser. No installation or build step is needed.

For local HTTP testing, run the following command from the repository directory.

```sh
python3 -m http.server 8000
```

Visit [http://localhost:8000](http://localhost:8000). Stop the server with Ctrl+C.

## Interactive features

- The Dark mode button follows the system preference on the first visit and saves the selected theme when browser storage is available.
- Each skill button displays a capability note. Use Tab to move between buttons, Enter or Space to activate them, or the arrow keys to select a neighboring skill.
- Copy Email copies the address and announces the result through a live status message.

## Manual browser checks

Use the browser’s responsive view at 320px and 375px to check for horizontal scrolling. Toggle the theme, reload to check persistence, and use the keyboard to select each skill and copy the email.

OpenAI Codex helped create and review the page and documentation. Browser checks during the review covered the narrow layout, keyboard controls, and copy confirmation.
