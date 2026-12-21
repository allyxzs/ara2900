# Contributing to ARA 2900 — Host · Kitchen

Thanks for helping this local-first, trilingual (EN/PT/ES) home and everyday agent grow.

## Ground rules
- **Local-first:** the page must work offline from `index.html`, with no account, tracking, remote fonts or network calls. Guest notes, menus and shopping lists never leave the device.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. When you add a hosting prompt, checklist or label in one language, add the other two in the same change and keep the READMEs in sync.
- **Real kitchen content:** prefer concrete hosting help (guest dietary notes, oven timelines, leftover safety) over generic filler.

## Before you commit
Run the test suite:

```sh
node tests/run.mjs
```

It checks that the agent page, the three READMEs, the banner and the workflows are present and consistent. CI runs the same command on every push and pull request.

## Making changes
- Keep commits small and focused, with a clear message.
- Open `index.html` directly in a browser to try your change; there is no build step.
- If you touch the guide or scenarios, mirror the change across EN, PT and ES sections.
- Never commit personal guest data, addresses or real shopping lists; use invented examples.
