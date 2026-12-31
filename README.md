# Study Loop

Study Loop is an early prototype for focused study: a small timer and task list that runs in a browser without accounts or dependencies.

## Getting started
Download the repository and open `index.html` in a modern browser. No build step or server is required.

## How it works
Choose a session length from 1 to 180 minutes, then start, pause or reset the countdown. Add tasks, mark them done or delete them.

Tasks are stored in this browser when localStorage is available; clearing site data removes them. They do not sync across devices. The timer resets on reload, so keep the page open during a session.

## Testing and next steps
A manual Chrome smoke test checked the countdown, task creation, completion, persistence after reload and deletion. There are no automated tests yet.

Potential improvements include automated tests, broader accessibility testing, timer persistence and optional completion alerts. Issues and pull requests are welcome.

## License
MIT. See `LICENSE` for details.
