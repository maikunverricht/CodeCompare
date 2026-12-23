# CodeCompare

> Gemeinsame Regeln aller Werkzeuge stehen in `.claude/rules/` (Kette L1–L4, Schritte 1–11, gemeinsame Blöcke, Beispielmodus, Arbeitsweise). Werkzeug mit Maik durchgehen: Skill `werkzeug-durchgehen`. Ruhiger Aufbau, Bewegung und Lesbarkeit: Skill `usability`.

## Was es ist

Review zu Schritt **7** (Feinentwurf ↔ Code). Vergleicht Code-Stände, zeigt je Auftrag Funktionen, Funktionen ohne L4, L4 ohne Änderung, betroffene Signale und den Testumfang.

## Wichtige Stellen

- Liest IndexedDB `wb-funktionsentwurf`, `wb-anforderungsbuch-data`, `wb-schaltplan-data` (Varianten).
- Schreibt `wb-codecompare-stand` (auftrag, funktionen, ohneL4, l4OhneAenderung, signale, testumfang); der TestcaseManager zeigt den Testumfang am Auftrag.
- Zuordnung L4 → Code ist der `fn`-Tag der L4. CodeCompare **prüft** nur; die Auswahl im Review schreibt `fn` über `wb-anf-fn`.
- Funktionen `kkFeZeigen`, `kkAuswerten`, `kkZeigen`; Block `WBBefund`.

## Immer

- Gemergt wird erst nach Maiks ausdrücklichem „Merge“.
- Allein geöffnet und im Arbeitsplatz (`?im=arbeitsplatz`) prüfen, mit Beispieldaten und mit echten Daten.
