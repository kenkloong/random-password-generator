# Random Password Generator

A single-file, offline password generator. Open `index.html` in any browser — no build step, no dependencies, no server.

## Features

- **Cryptographically secure randomness** — uses `crypto.getRandomValues()` with rejection sampling (no modulo bias), not `Math.random()`.
- **Customizable character sets** — lowercase, uppercase, digits, symbols, plus an option to exclude ambiguous characters (`0 O 1 l I`).
- **Length 4–64** and batch generation of 1, 3, 5, or 10 passwords at once.
- **Strength meter** — Shannon entropy estimate in bits (length × log₂ pool size) with a Very weak → Very strong rating.
- **One-click copy** — copy the shown password, or click any entry in the history list to copy it.
- **Private by design** — everything runs locally in the browser; passwords never leave the page. History lives only in the current page session.

## Usage

1. Open `index.html` in a browser (double-click, or serve with any static server).
2. Adjust length and character sets, choose how many passwords to generate.
3. Click **Generate**, then **Copy** — or click a password in the history list to copy it.

## How strength is estimated

Entropy ≈ length × log₂(pool size). For example, 16 characters drawn from all four sets (94 characters) ≈ 105 bits — rated "Very strong". Short passwords from a small pool score low, which the meter shows honestly.
