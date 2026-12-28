---
area: intake
tags: [briefing, projektordner, inventar, scope, fehlende-dateien]
---

# Meta-Lesson: Geliefertes Briefing früh gegen den realen Ordnerinhalt abgleichen

- **Datum:** 2026-06-22
- **Lauf:** Datenprüf-Agent (Werkzeug-Agent um fertige Python-Pipeline)
- **Signalquelle:** Selbst-Retro (Erfolg → Methodik machen)

## Was passierte
Der User verwies auf einen Ordner mit einem **Brief**, der die Soll-Architektur beschrieb. Der erste
Ordner-Stand war jedoch **unvollständig**: mehrere im Brief referenzierte Bausteine
(`normalisierer_engine.py`, `mapping_*.py`, `anonymisieren*.py`) **fehlten**. Ich habe das früh erkannt
und **konkret benannt**, woraufhin der User sie nachlieferte. Das verhinderte, dass ich auf falschem
Scope plante (sonst hätte ich evtl. fehlende Skripte „neu bauen" wollen).

## Ursache
Kein Fehler, aber kein expliziter Schritt in der Methodik: `phase-0`/`phase-1` sagen „nach
Material/Beispielen fragen", nicht aber „**Soll (Briefing-Referenzen) gegen Ist (Ordnerinhalt)
abgleichen** und Lücken/Dubletten benennen, bevor Spec & Scope stehen".

## Künftig besser (konkrete Regel)
Bei geliefertem Projektordner + Briefing: **früh ein Inventar** ziehen und die im Briefing genannten
Artefakte gegen die real vorhandenen abgleichen. Fehlende Teile **und Dubletten** (hier: `…(1).xlsx`,
doppelte Root-/`beispiele/`-Dateien) **proaktiv benennen**, bevor die Spec fixiert wird — der Scope
hängt davon ab.

Verknüpft: [[index]] · [[gehirn-um-bestehende-pipeline-scaffold]]
