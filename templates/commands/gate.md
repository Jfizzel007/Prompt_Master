---
description: Verifikations-Gate ausführen — deterministische Checks + bei nicht-trivialen Schritten adversarialer Review (Befunde vor Verdict).
argument-hint: "[optional: was geprüft werden soll]"
---

Führe das Verifikations-Gate für die letzte Änderung aus ($ARGUMENTS, falls angegeben).

1. **Deterministisch zuerst:** Verify-Befehl aus CLAUDE.md laufen lassen (Build/Tests/Lint).
   Output vollständig ansehen, nicht nur Exit-Code.
2. **Probes:** mindestens ein Check **abseits des Happy Path** (Grenzwert, leerer Zustand, falsche
   Eingabe, schneller Doppelklick …).
3. **Review nur, wo er sich lohnt:** Bei trivialen Schritten (wenige Zeilen, klarer Verify) endet das
   Gate hier — du verifizierst ohnehin selbst, ein zusätzlicher Reviewer wäre Über-Verifikation. Bei
   **nicht-trivialen oder riskanten** Schritten (mehrere Dateien, Logik, Daten, Security, Architektur)
   den `reviewer`-Subagenten holen: frischer Blick, read-only, meldet **alle** Befunde mit Schwere und
   Konfidenz, **erst Befunde, dann `VERDICT`**. Nur `GATE`-Befunde zählen fürs Urteil.
4. **Ergebnis:**
   - **PASS** → kurz bestätigen (was geprüft wurde, womit). `RISIKO`/`STIL`-Befunde ggf. als Backlog notieren.
   - **FAIL** → Befunde + kürzester Fix; Eskalationsregel aus CLAUDE.md.

Was nicht prüfbar war, ist nicht geprüft — sag das, statt das Gate grün zu reden.
