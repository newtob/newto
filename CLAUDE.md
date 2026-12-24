# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A GitHub profile README (`newtob/newto`) rendered as a neofetch-style ASCII card. There is no build, lint, or test tooling; the content is hand-edited SVG. Work happens directly on `main` and is pushed to `origin/main`.

## Architecture

- `README.md` is only a wrapper: a `<picture>` that serves `dark_mode.svg` when `prefers-color-scheme: dark` and `light_mode.svg` otherwise. Both are loaded from `raw.githubusercontent.com/.../main/`, so changes only show on the profile after they are pushed to `main`.
- `dark_mode.svg` and `light_mode.svg` are **two copies of the same document** and must be edited in lockstep. They differ only in the CSS colours (`.key`, `.value`, `.cc`, the `<rect>` background, the text `fill`) and the ASCII-art characters. Every text or number change goes into both files.
- Each SVG has two `<text>` blocks: the ASCII portrait on the left (x=15, y=30..910, 20px rows) and the info panel on the right (x=866, 30px rows). Leave the portrait alone unless asked.

## Editing conventions

- Info lines are `<tspan>` runs: a `.key` label, a padding `<tspan>` of spaces, then a `.value`. Values are aligned by hand with spaces (`white-space: pre`), so when a label or value changes length, adjust the padding to keep the columns aligned (right-aligned numbers in the stats block).
- Text is not auto-wrapped. Long values continue on the next row using a `.cc` line of dots as the label (see `Interests.Software`), and the rows are placed at fixed `y` values.
- The canvas size is hard-coded in the root `<svg>` and the `<rect>` (`width`/`height`, currently 1600px by 950px). If a line grows wider than the canvas, widen both attributes in both files.
- Links in the panel are `<a href>` wrappers around a `<tspan class="value">`.
- Check edits with `git diff -U0` and look at both files. Confirm the changes are identical apart from the colours and ASCII art.
