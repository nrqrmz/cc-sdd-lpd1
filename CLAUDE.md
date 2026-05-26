# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Landing page for a photography course.

## Stack constraints

Vanilla HTML, CSS, and JavaScript only — **no frameworks, no build step, no package manager, no bundler**. Do not introduce React, Vue, Tailwind, TypeScript, npm dependencies, or any tooling that would require a build pipeline. If a task seems to call for one, push back and find a vanilla solution.

Persistence (when needed) uses `localStorage`. Do not add a backend, database, or external storage service.

## Layout

The whole site is three files at the repo root:

- `index.html` — markup, the single page
- `style.css` — all styles
- `main.js` — all behavior

Keep it that way unless the page genuinely grows enough to justify splitting. New sections are HTML inside `index.html`, not new files.

## Running and verifying

There are no build/test/lint commands. To see changes, open `index.html` in a browser (or use the Playwright MCP server, which is enabled in `.mcp.json`, to drive the page programmatically when verifying UI changes).
