---
area: scaffold
tags: [smoke-test, gate, venv, windows, subprocess, llm-backend, verify-befehl]
---

# Meta-Lesson: Jeden dokumentierten Gate-Befehl wörtlich im Zielordner ausführen — inklusive eines echten Backend-Aufrufs

- **Datum:** 2026-09-08
- **Lauf:** Schreib-Coach (Python-CLI, Windows)
- **Signalquelle:** Smoke-Test (frischer Agent, VERDICT FAIL mit zwei GATE-Befunden)

## Was passierte
1. Der dokumentierte Validate-Befehl lautete an sechs Stellen `python -m <paket> …`. Auf dem Rechner ist
   `python` der Windows-Store-Stub ohne das Paket; nur `.venv\Scripts\python` funktioniert. Ich hatte das Gate
   mit dem venv-Python geprüft, aber die Doku mit dem kurzen Befehl geschrieben — `PLAN.md` hakte damit einen
   Befehl ab, der beim nächsten `/gate` fehlgeschlagen wäre.
2. Das LLM-Backend rief `subprocess.run(["claude", …])`. Unter Windows ist `claude` ein `claude.CMD`-Wrapper,
   den `CreateProcess` nicht auflöst → `FileNotFoundError`. Ich hatte `claude -p` nur in der Shell getestet,
   nie durch den gescaffoldeten Code.

## Ursache
Der Smoke-Test prüfte Vollständigkeit, Platzhalter und Konsistenz, aber nicht: **Läuft jeder in CLAUDE.md,
PLAN.md und Commands notierte Befehl genau so, wie er dasteht, aus einer frischen Shell?** Und: Ein Wrapper
um ein externes Tool ist erst verifiziert, wenn der **Code** ihn aufgerufen hat, nicht die Hand.

## Künftig besser (konkrete Regel)
1. Smoke-Test-Punkt 7: alle dokumentierten Gate-/Verify-Befehle **wörtlich** ausführen (`grep` nach
   Backticks in CLAUDE.md/PLAN.md/commands), Exit-Code und Output prüfen.
2. Scaffoldet das Projekt einen Wrapper um ein externes Tool (LLM-CLI, Engine, PDF-Renderer): **ein echter
   Aufruf durch den Wrapper** gehört zum Meilenstein-0-Gate; unter Windows `shutil.which()`-Pfad speichern
   und verwenden (`.CMD`/`.BAT`-Wrapper).
3. Auf Windows nie nacktes `python` in Gate-Befehlen — immer den venv-Pfad, und die Allow-Regeln in
   `settings.json` daran ausrichten.

Verknüpft: [[index]] · [[plan-erledigte-scaffold-schritte-abhaken]] · [[verify-und-run-helfer-fuer-engine-projekte]]
