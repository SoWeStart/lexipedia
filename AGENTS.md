# Coding-agent instructions — Lexipedia

**Start here:** [Projektübergabe / handoff](docs/HANDOFF.md), [100 historische Pedantle-Rätsel](docs/REFERENCE_PUZZLES.md) and [README](README.md). Treat the current GitHub `main` branch, not old chats, as source of truth.

## Product contract

- Free, static GitHub Pages/PWA: https://sowestart.github.io/lexipedia/ . No daily limits, paid APIs, mandatory login, or persistent self-hosted PC.
- Word-by-word Wikipedia introduction guessing, including intuitive per-token **semantic** hints, exact+inflection matches, and exact-only title.
- **Never** show content guesses like `animal` as hints for function words `a`, `is`, `the`; retain tests for this.
- Hidden token tap briefly shows number of letters without counting as a guess.
- Curated, balanced, broadly recognizable yet interesting Wikipedia topics, rather than unrestricted random articles. Both German and English.
- Distinct editorial/archival UI; **no generic AI dashboard styling and no starter-word chips**.
- Friend challenge links for the same article; do not describe as live synchronized multiplayer.
- Every user-facing project status message should include the **direct website link** https://sowestart.github.io/lexipedia/ .

## Before a change

1. Read `docs/HANDOFF.md`, the target modules, issues and latest commit/Actions.
2. Run `npm test` (Node 22), add a regression test for bug fixes.
3. For front-end changes validate real desktop/mobile browser behavior when possible; inspect runtime errors and cache versioning (`index.html`, imports, `sw.js`).
4. Report independently verified results separately from unit tests or mock-only results. If model CDN/site cannot be reached, say so plainly.
5. Update `docs/HANDOFF.md` when architecture, limitations, or priorities change.

## Where things live

- `src/app.js` state/DOM/storage/share, `src/core.js` morphology & reveal rules, `src/semantic-worker.js` browser ML, `src/wiki.js` Wikipedia API/selection, `src/pool.js` curated article titles/weights, `src/language.js` UI translations.
- `styles.css` independent visual design, `index.html` shell, `sw.js` static cache, `tests/*.test.js` Node tests, `.github/workflows/test.yml` CI.
- Open benchmark: https://github.com/SoWeStart/lexipedia/issues/1 .
