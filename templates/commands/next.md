---
description: Nächsten offenen PLAN-Schritt umsetzen — kompletter Orchestrator-Loop mit Routing, Gate und Vault-Eintrag.
---

Arbeite den nächsten offenen Schritt aus `PLAN.md` ab. Du bist der **Orchestrator** (siehe
CLAUDE.md „Modell-Routing"). Die Reihenfolge zählt hier:

1. **Schritt holen:** Erster `[ ]`-Schritt in `PLAN.md` → auf `[~]` setzen. Lies den passenden
   `spec.md`-Abschnitt und **nur** die zur `area` passenden Lessons aus `vault/lessons/`.
2. **Routing:** Braucht der Schritt nur wenige Tool-Calls (ein paar Reads, eine Handvoll Edits, ein
   klarer Verify)? → **selbst** machen; ein Subagent kostet Kontextaufbau + Bericht und lohnt sich nicht.
   Größeres, klar umrissenes Stück → `builder`-Subagent (Sonnet). Mehrdeutig/architektonisch/riskant →
   selbst (Opus), ggf. erst Plan-Mode. Parallel nur bei wirklich getrennten Strängen
   (`isolation: worktree`).
   **Delegations-Prompt** = Zweck („wofür, für wen — was das Ergebnis ermöglicht", aus `spec.md`) +
   Auftrag + Gate + relevante Dateien + relevante Lessons. Einmal präzise briefen; delegierte Arbeit
   danach nicht neu herleiten.
3. **Gate:** `/gate` (Verify-Befehl + Probes; Reviewer nur bei nicht-trivialen Schritten).
4. **Bei PASS:** Schritt auf `[x]` · `git commit` mit kurzer Message · Eintrag in `vault/log.md` ·
   bei nennenswerter Entscheidung/Erkenntnis: `vault/decisions/` bzw. `/lesson`.
5. **Bei FAIL:** erst **Triage** (Root-Cause: fehlendes Tool? Output-Struktur? Kontext-Widerspruch?),
   dann Eskalation laut CLAUDE.md (Opus mit Fehler als Kontext; nach 2. Fail: anhalten, User
   informieren, Lesson schreiben).
6. **Bericht:** Ergebnis zuerst (was ist jetzt anders) · Gate-Ergebnis mit Befehl · nächster offener
   Schritt. Nur berichten, was ein Tool-Ergebnis dieser Session belegt.

Den nächsten Schritt nur anschließen, wenn der User es ausdrücklich verlangt hat.
