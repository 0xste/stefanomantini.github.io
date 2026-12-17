# Agent instructions

Static site: `index.html` and `CNAME`, served by GitHub Pages from `master`. Merging publishes it.
Follows https://agents.md; the defaults below apply unless the owner says otherwise.

## Simplicity
- One HTML file, no build step, no dependencies. Keep it that way unless asked.
- Use the platform before a library.

## Frontend
- Put visitor input on the page as text (`textContent`), never `innerHTML`.
- Keep it usable by keyboard and on a narrow screen; label controls.
- Don't add third-party scripts, trackers or requests without asking.
- The "secret files" in the terminal are a joke. Only ever put made-up data in them.

## Checking
- CI only checks that the inline scripts parse. Open the page and try the commands you touched.

## Git
- Branch and open a PR. No secrets or personal data, including commit emails.
- Pin actions to a full commit SHA with the version in a comment.
