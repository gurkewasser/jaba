# Jaba

Website and legal pages for JABA, a budgeting app for iPhone.

Published with GitHub Pages:

- https://gurkewasser.github.io/jaba/ (landing page)
- https://gurkewasser.github.io/jaba/support (help and contact, English)
- https://gurkewasser.github.io/jaba/support-de (Hilfe und Kontakt, Deutsch)
- https://gurkewasser.github.io/jaba/privacy (privacy policy, English)
- https://gurkewasser.github.io/jaba/privacy-de (Datenschutzerkl&auml;rung, Deutsch)

## How to edit

The pages are plain HTML files in `docs/`, one stylesheet in `docs/assets/`.
GitHub Pages serves `docs/` on the `main` branch; pushing to `main` publishes the change.
Only files inside `docs/` are published.

## Updating the last-updated date

When a JABA version changes what leaves the device, update both policy
pages (`docs/privacy`, `docs/privacy-de`) before that version ships, and
bump the "last updated" date at the top of each page.

## App privacy questionnaire (App Store Connect)

Answers are: JABA collects no data. All financial data stays on device;
iCloud is used only opt-in for user backups;
the only network request is opt-in exchange rates from api.frankfurter.dev
containing a currency code.
