---
description: Verifikations-Gate ausführen — deterministische Checks + adversarialer Review (Befunde vor Verdict).
argument-hint: [optional: was geprüft werden soll]
---

Führe das Verifikations-Gate für die letzte Änderung aus ($ARGUMENTS, falls angegeben).

1. **Deterministisch zuerst:** Verify-Befehl aus CLAUDE.md laufen lassen (Build/Tests/Lint).
   Output vollständig ansehen — nicht nur Exit-Code.
2. **Probes:** Mindestens einen Check **abseits des Happy Path** (Grenzwert, leerer Zustand,
   falsche Eingabe, schneller Doppelklick …).
3. **Adversarialer Review:** `reviewer`-Subagent (frischer Blick, read-only) mit Bug-Hunt-Haltung:
   „Nimm an, es gibt Probleme — finde sie." Er liefert **erst alle Befunde mit Datei:Zeile,
   DANN als letzte Zeile das Verdict** (PASS/FAIL).
4. **Ergebnis:**
   - **PASS** → kurz bestätigen (was geprüft wurde, womit).
   - **FAIL** → Befunde + kürzester Fix; Eskalationsregel aus CLAUDE.md anwenden.

Niemals das Gate „grün reden": Wenn etwas nicht prüfbar war, ist es **nicht geprüft** — sag das.
