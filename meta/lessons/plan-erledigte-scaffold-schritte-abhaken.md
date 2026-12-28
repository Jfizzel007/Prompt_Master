---
area: templates
tags: [plan, gates, handover, next]
---

# Meta-Lesson: Im PLAN bereits durch den Scaffold verifizierte Schritte als `[x]` markieren

- **Datum:** 2026-06-18
- **Lauf:** IDLE Game (Godot-Idle-RPG, Desktop)
- **Signalquelle:** Selbst-Retro (Vor-Start-Review)

## Was passierte
Der erste M0-Schritt im `PLAN.md` lautete „Projekt bootet headless ohne Fehler; Struktur steht — Gate:
verify grün". Genau das **stellt der Scaffold selbst her und verifiziert es** (Test-Harness lief 3/3
grün, committet). Trotzdem stand der Schritt als offen `[ ]` da → beim ersten `/next` würde der Agent
einen **bereits erledigten** Schritt „prüfen", statt mit echter Arbeit (Autoloads) zu starten.

## Ursache
`templates/PLAN.md.template` und `phase-1-scaffold.md` Schritt 4 trennen nicht zwischen „der Scaffold
erfüllt diesen Schritt schon" und „echte erste Aufgabe". Das Statussymbol-Prinzip („nur Verifiziertes
ist `[x]`") wurde auf den Scaffold-Output selbst nicht angewandt.

## Künftig besser (konkrete Regel)
1. Beim Schreiben von `PLAN.md`: Schritte, die der **Scaffold bereits verifiziert** (Projekt bootet,
   Test-Harness/Gate grün, Git initialisiert), direkt als **`[x]` mit Commit-Verweis** eintragen — so
   startet `/next` auf der ersten **offenen** = echten Aufgabe.
2. **Promotion-Kandidat:** kurzer Hinweis in `templates/PLAN.md.template` (Kommentar) +
   `references/phase-1-scaffold.md` Schritt 4.3.

Verknüpft: [[index]] · [[verify-und-run-helfer-fuer-engine-projekte]]
