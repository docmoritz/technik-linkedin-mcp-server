# af-008046 — @modelcontextprotocol/sdk 1.27.1 -> 1.32.0

Befund 7e8318891bbe0b66: CVE-2026-104850, CVE-2026-111767, CVE-2026-111768, GHSA-f897-62hf-6gxq (behoben in 1.30.1 / 1.31.0 / 1.32.0).

- Aenderung: package.json Untergrenze ^1.32.0, package-lock.json auf 1.32.0 (`npm install @modelcontextprotocol/sdk@1.32.0 --package-lock-only`).
- Beleg (Kopie unter $TMPDIR, `npm ci`, `npm rebuild better-sqlite3`):
  - `npm ls @modelcontextprotocol/sdk` -> 1.32.0
  - `npx tsc --noEmit` -> ohne Ausgabe
  - `npx vitest run` -> Test Files 8 passed, Tests 77 passed
  - `npm audit` listet das Paket nicht mehr.
- Ausrollen (Basis neu bauen) macht der Aufrufer/CIO.
