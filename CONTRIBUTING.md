# Contributing to ARA 2985 — Host · Music at Home

Thanks for helping the Host welcome people with music at home.

## Local-first principles
- The page must work offline from `index.html`; no accounts, no tracking, no required network calls.
- User data (playlists, guest notes, volumes, language) stays in browser storage on the device.
- Never add analytics, remote fonts or third-party scripts without a local fallback.

## Run the tests
```sh
node tests/run.mjs
```
Tests must pass before and after your change. Add a check in `tests/run.mjs` when you add a user-facing string or a hosting rule (arrival, conversation, peak, wind-down).

## i18n parity (EN / PT / ES)
- Every user-facing string exists in English, Português (pt-BR) and Español — no language left behind.
- Keep `README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md` and `examples/scenarios.md` in sync: same sections, same meaning, natural wording in each language.
- Check accents and inclusive, neighbour-friendly language in all three.

## Making changes
1. Keep changes small and specific to the Host role: welcoming guests, rooms, volume, occasion flow.
2. Test in a browser with the network off; verify language switching and saved preferences.
3. Run `node tests/run.mjs` and describe the change, the occasion it improves, and the i18n updates in your pull request.

## Accessibility
Keyboard navigation, visible focus, sufficient contrast, and volume guidance that respects hearing aids and sleeping children are part of done.
