# af-008057 — hono CVE-2026-54290 (hoch)
- Ursache: transitive Abhängigkeit hono 4.12.8 im package-lock.json (nicht in package.json).
- Fix: `overrides.hono = 4.12.25` (wie tinypool/ip-address), Lock neu aufgelöst.
- Beleg: `npm ls hono` → hono@4.12.25 overridden; `npx vitest run` → 8 Dateien, 77 Tests bestanden.
- Rest (Merge, Ausrollen) macht der CIO.
