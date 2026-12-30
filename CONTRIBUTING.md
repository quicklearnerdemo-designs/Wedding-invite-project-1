# Contributing

Thank you for your interest in improving this wedding invitation template. Contributions of all sizes are welcome: bug reports, design ideas, documentation fixes, and code.

## Ways to help

- **Report a bug:** Open an issue with what you did, what you expected, and what happened. Include your browser and screen width (for example, 390px for a typical phone).
- **Suggest a feature:** Open an issue first and describe the problem it solves. Small, focused ideas are easiest to review.
- **Improve the docs:** Fix typos or unclear steps in `README.md` through a pull request.
- **Add a fix or feature:** Open an issue first, then submit a pull request that references it.

## Run the project locally

No build step or installation is needed.

1. Clone the repository: `git clone https://github.com/quicklearnerdemo-designs/wedding-invite-project-1.git`
2. Open `index.html` in a browser, or run a local server: `python3 -m http.server 8000` and visit `http://localhost:8000`.
3. Check the layout at 360px, 390px, and 430px wide in your browser's device toolbar.

## Guidelines for pull requests

- **Keep changes small and focused.** One fix or feature per pull request.
- **Keep the project self-contained.** It is a single `index.html` file. Do not add build tools, frameworks, or external scripts.
- **Only Google Fonts may be loaded externally.** Do not add external images, analytics, or third-party scripts.
- **Keep personal details out of code changes.** Couple names, dates, and venues belong in the `CONFIG` block, not hard-coded in the layout.
- **Test on a phone-sized screen.** Make sure nothing overflows horizontally and the interactive parts still work with touch.
- **Respect reduced-motion settings.** Any new animation must still work with `prefers-reduced-motion`.
- **Describe your change.** Explain what changed, why, and how you tested it.

## Commit messages

Use short, clear messages in the present tense, for example: `Fix countdown label on narrow screens`.

## License

By contributing, you agree that your contributions will be released under the MIT License in [LICENSE](LICENSE).
