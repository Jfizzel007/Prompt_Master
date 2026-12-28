---
area: scaffold
tags: [guardrails, vertraulichkeit, freigabe, audit, haertegrad]
---

# Meta-Lesson: Freigabe-Protokoll als Audit-Feature (Vertraulichkeits-/Überzeugungs-Pilot)

- **Datum:** 2026-07-04
- **Lauf:** Import-Werkstatt (Pilot)
- **Signalquelle:** Anforderung aus dem Intake (vertrauliche Daten, jede Aktion erst nach Freigabe)

## Was passierte
Gefordert war ein Härtegrad, den es bisher nicht als Muster gab: Der erzeugte Agent soll
**vor jeder Aktion** (a) die Anweisung in eigenen Worten wiederholen, (b) sein Vorhaben konkret
beschreiben (welche Dateien lesen/ändern, welche Befehle), (c) auf Freigabe/Korrektur warten —
plus Least-Privilege-Sicht (nur Benanntes einsehen). Zweck des Piloten ist, **KI-Arbeit nachvollziehbar und
kontrollierbar zu machen** — Kontrolle/Auditierbarkeit ist hier das Produkt,
nicht Geschwindigkeit.

## Ursache
`[[agent-haertegrad-nach-zweck]]` kannte nur kundengerichtet=hart vs. intern=weich. Neu ist die
dritte Achse: **Vertrauens-Piloten** (vertrauliche Daten, hoher Nachweisbedarf) = maximale
Prozess-Härte bei beliebigem Inhalt.

## Künftig besser (konkrete Regel)
Bewährtes Bau-Muster (hier komplett umgesetzt, Smoke-Test PASS):
1. **Freigabe-Protokoll als 🔒-Regel Nr. 1** ganz oben in der Projekt-CLAUDE.md (Echo → Vorhaben →
   Freigabe abwarten → nur freigegebener Umfang).
2. **Audit-Trail `vault/freigaben.md`** (Datum · Anweisung · freigegebener Umfang · Ausgeführt ·
   Ergebnis) — das Vorzeige-Artefakt für die Stakeholder.
3. **`/next` bekommt einen Freigabe-Stopp** (Schritt präsentieren, warten) statt Autonomie;
   „wiederhole NICHT automatisch" wird hier Pflicht je Schritt.
4. **Technische Riegel doppelt zur Orga-Regel:** `permissions.deny` auf `Edit/Write(anlieferung/**)`
   + Baseline, `Bash(git *)`, `WebSearch`, `WebFetch` — und in CLAUDE.md dokumentieren, dass das
   Aufheben eines Riegels ein bewusster, protokollierter Akt ist.
5. **Anlieferungs-Zone als erklärbare Sandbox:** nur was der Mensch hineinlegt, ist überhaupt
   Thema; Ablegen ≠ Lese-Erlaubnis (die kommt per Freigabe).
6. PLAN-Meilenstein 1 beginnt mit einem **Trockenlauf des Protokolls** (Prozess-Gate, nicht Code).

Verknüpft: [[index]] · [[agent-haertegrad-nach-zweck]] · [[lokal-only-kein-git-modus]] ·
[[pilot-werkstatt-ohne-bestandscode]]
