# Rule-Based AI Chatbot 🤖

A simple **rule-based chatbot** built with vanilla HTML, CSS, and JavaScript — no frameworks, no build tools, no backend. It demonstrates the foundational logic behind AI systems: input sanitization, dictionary-based intent matching, fallback handling, and a clean exit strategy.

**Live demo:** _add your GitHub Pages link here after deployment_

## What it does

- Runs a continuous chat loop in the browser (the JS equivalent of Python's `while True`)
- Sanitizes input (`lowercase` + `trim`) so `"Hello"`, `"HELLO"`, and `" hello "` all match the same rule
- Looks up a response from a dictionary of 10+ predefined intents — an O(1) lookup instead of a long if-elif chain
- Falls back to a default response (`"I do not understand."`) when no rule matches
- Exits cleanly when the user types `bye`, `exit`, or `quit`

## Why a dictionary instead of if-elif?

| Approach | Performance | Maintainability |
|---|---|---|
| `if / elif` ladder | O(n) — slows down as rules grow | Fragile, hard to scale |
| Dictionary lookup (`.get()` pattern) | O(1) — constant time regardless of size | Add a rule by adding one key-value pair |

This project uses the dictionary approach throughout.

## Tech stack

- HTML / CSS / JavaScript (no dependencies)
- Deployed via GitHub Pages

## Project background

This was built as **Project 1** of the DecodeLabs Industrial Training Kit (AI track) — the foundation milestone before moving into probabilistic/generative AI systems. The goal: prove control flow and decision-making logic before building anything that "learns."

## Run locally

Just open `index.html` in any browser. No install, no server needed.
