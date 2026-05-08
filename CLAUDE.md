# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-page VAT calculator (`index.html`). No build step — open the file directly in a browser.

## Architecture

Everything lives in one self-contained file:

- **HTML** — layout and form controls (amount input, VAT rate selector, custom rate field)
- **CSS** — inline `<style>` block; uses CSS custom properties and flexbox
- **JS** — inline `<script>` block; no dependencies

Key JS functions:
- `setMode('excl'|'incl')` — switches between "add VAT to net" and "extract VAT from gross" modes
- `getRate()` — reads rate from `<select>` or the custom input
- `calculate()` — runs on every input event; updates the results panel

## Conventions

- No framework, no bundler, no npm. Keep it a single file.
- Format numbers with `toLocaleString` (locale-aware decimal/thousand separators).
- The results panel is hidden (`display:none`) until valid input is present.
