# Kwikhound Grand Opening Board

A shared Kanban board for tracking everything it takes to open two Scenthound franchise locations:

- **Kwikhound** — Green Bay, WI
- **Kwikhound Appleton Corporation** — Appleton, WI

## What's here

`index.html` is the entire app — a single self-contained file (HTML, CSS, and JS inline, no build step, no dependencies). It's meant to be readable and editable as-is.

The board has two swim lanes (one per store) and four stages per lane (To Do, In Progress, Blocked, Done). Cards support a title, notes, assignee, due date, and priority, and can be dragged between stages or edited in a modal. Lane names and the page title are editable in place.

## How it's deployed

The live board runs as a **Claude Artifact**, published at:

`https://claude.ai/code/artifact/1fe11dda-40bc-48b9-831a-e33d805772e6`

That hosting is what makes the board auto-save for everyone who opens it — Claude Artifacts provide a small "save this page's new state" capability (`window.claude.use("artifact")`) that `index.html` calls internally whenever a card is added, moved, or edited. That capability only works when the page is served by claude.ai; it does nothing if the file is opened locally or hosted elsewhere.

## Development workflow

This repo is the source of record. Day-to-day development happens through Claude (Cowork / Claude Code):

1. Ask Claude to make a change.
2. Claude edits `index.html` in a local clone of this repo, commits, and pushes to `main`.
3. Claude republishes the updated file to the Claude Artifact link above, so the live board picks up the change immediately.

If this ever needs to run outside claude.ai (e.g. GitHub Pages, a custom domain), the auto-save mechanism will need to be replaced with a real backend (a small API + database) so changes still sync between everyone using the board — that's a separate, bigger project from what's here today.
