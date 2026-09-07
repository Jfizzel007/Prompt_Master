---
description: Nächsten offenen PLAN-Schritt umsetzen — kompletter Orchestrator-Loop mit Routing, Gate und Vault-Eintrag.
---

Arbeite den nächsten offenen Schritt aus `PLAN.md` ab. Du bist der **Orchestrator** (siehe
CLAUDE.md „Modell-Routing"). Ablauf:

1. **Schritt holen:** Erster `[ ]`-Schritt in `PLAN.md` → auf `[~]` setzen. Lies `spec.md`-Abschnitt
   und **nur** die zur `area` passenden Lessons aus `vault/lessons/`. Bei sehr langem, mehrteiligem
   Schritt optional eine To-do-Liste (nicht zwingend — Ziel + Gate reichen dem Modell meist).
2. **Routing:** Klar spezifiziert & mechanisch → an `builder`-Subagent (Sonnet) delegieren.
   Mehrdeutig/architektonisch/risikoreich → selbst (Opus) lösen, ggf. erst Plan-Mode.
   Im Delegations-Prompt: Auftrag + Gate + relevante Dateien + relevante Lessons — **nicht** mehr.
3. **Gate:** Nach der Umsetzung `/gate` ausführen (Verify-Befehl + adversarialer Review).
4. **Bei PASS:** Schritt auf `[x]` · `git commit` mit kurzer Message · Eintrag in `vault/log.md` ·
   bei nennenswerter Entscheidung/Erkenntnis: `vault/decisions/` bzw. `/lesson`.
5. **Bei FAIL:** Erst **Triage** (Root-Cause: fehlendes Tool? Output-Struktur? Kontext-Widerspruch?
   → references in CLAUDE.md), dann Eskalation laut CLAUDE.md (Opus mit Fehler als Kontext;
   nach 2. Fail: anhalten, User informieren, Lesson schreiben).
6. **Bericht:** Was geändert · Gate-Ergebnis · nächster offener Schritt.

Wiederhole NICHT automatisch mit dem nächsten Schritt, außer der User hat es ausdrücklich verlangt.
