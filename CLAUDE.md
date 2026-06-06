# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A single-file, dependency-free to-do list web app. Everything — markup, CSS, and JavaScript — lives in `index.html`. There is no build step, package manager, test suite, or server: open `index.html` directly in a browser to run it.

## Architecture

State lives entirely in the browser. The `tasks` array (objects: `{ id, text, done }`) is the single source of truth, persisted to `localStorage` under the key `todo.tasks` via `load()`/`save()`.

The data flow is uniform: every mutation (`addTask`, `toggleTask`, `deleteTask`, `clearDone`) updates the `tasks` array, calls `save()`, then calls `render()`. `render()` clears and fully rebuilds the `<ul>` from `tasks` on each call — there is no incremental DOM diffing, so any UI change must be reflected by editing `render()`.

The "remaining today" counter and footer count are both derived in `render()` from `tasks.filter(t => !t.done)` — keep them consistent if you change completion logic.
