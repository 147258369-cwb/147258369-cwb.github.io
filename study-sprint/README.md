# Study Sprint

Study Sprint is a small, local-first focus timer for students who want to turn an open-ended study session into one manageable block. It includes 25- and 50-minute focus timers, a five-minute break, a task checklist, and a session counter.

## Try it

Open the published [Study Sprint demo](https://147258369-cwb.github.io/study-sprint/). It runs in a modern browser and needs no account, server, package install, or build step.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Choose a timer length and press **Start sprint**. Add tasks in **Today's list**.

The timer state, task list, and session totals are stored in this browser's `localStorage`. They stay on this device and are not sent to a server. Clearing browser storage removes the saved data.

## Main interactions

- Choose a 25-minute or 50-minute focus sprint, or a five-minute short break.
- Start, pause, resume, and reset the timer.
- Add tasks, mark them complete, and delete them.
- View completed focus sprints and accumulated focus minutes.
- Use the layout on desktop or a narrow mobile screen.

## How I checked it

After publishing, I tested the public page without needing a GitHub login. I checked that it loads over HTTPS, the timer starts and pauses, task items can be added and completed, the short-break mode works, and a running timer keeps its countdown after a reload. The project has no external runtime dependencies or backend.

## AI assistance

I used DeepSeek Harness to help plan the page and draft parts of the HTML, CSS, and JavaScript. I reviewed the generated code, adjusted the timer behavior, and tested the published controls myself. The checks above are the results I observed on the live page.

## Built with

HTML, CSS, and vanilla JavaScript. No external assets, frameworks, analytics, or credentials are used.

## Attribution

Original small project created for the Week 12 portfolio assignment. No third-party assets are included.
