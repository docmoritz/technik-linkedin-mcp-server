# Beleg af-005058 — proxy-addr CVE-2026-90711

- Ursache: package-lock.json pinnte transitiv (via express) proxy-addr 2.0.7 (kritisch, CVE-2026-90711).
- Fix: `npm update proxy-addr --package-lock-only` -> 2.0.8 (express erlaubt ^2.0.7, package.json unveraendert).
- Beleg: `git diff package-lock.json` zeigt node_modules/proxy-addr 2.0.7 -> 2.0.8 (resolved + integrity); npm registry listet 2.0.8.
- Rueckweg: Commit revertieren.
- Offen (macht der Aufrufer/CIO): Merge, Ausrollen, Nachmessung durch die Sicherheitswache.
