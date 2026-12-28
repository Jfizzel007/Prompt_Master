---
area: scaffold
tags: [modus, bestandscode, pilot, datenvertrag]
---

# Meta-Lesson: Pilot-Werkstatt ohne (noch nicht freigegebenen) Bestandscode

- **Datum:** 2026-07-04
- **Lauf:** Import-Werkstatt (Pilot)
- **Signalquelle:** Selbst-Retro

## Was passierte
Geplant war ein „Gehirn um bestehenden Code" (Modus B), der Code stand aber (noch) nicht zur
Verfügung — vorhanden waren nur **Beispieldaten des Datenmodells** (JSON). Modus B aus `references/phase-1-scaffold.md` §2b setzt aber voraus,
dass der Bestand vorliegt (permissions.deny auf reale Dateien, Reproduktions-Gate gegen echten Output).

## Ursache
Fehlende dritte Variante zwischen Greenfield und Modus B: **„Pilot um den Daten-Vertrag"** —
der Bestand ist nur über seine **Schnittstelle/Datenstruktur** greifbar, nicht als Code.

## Künftig besser (konkrete Regel)
Wenn Bestandscode nicht verfügbar/freigegeben ist, aber seine **Datenstrukturen** (Beispiel-Outputs,
Schnittstellen-Dateien) vorliegen: Werkstatt **um den Daten-Vertrag** scaffolden —
1. Beispieldaten als **Referenz-Baseline** ins Projekt kopieren (`referenz/`) + per Skript auf
   interne Konsistenz prüfen (Entitäten, Referenzen zählen — das ergab hier die halbe Spec).
2. **Deterministischer Struktur-Validator** gegen dieses Modell = das Gate (Verallgemeinerung des
   Struktur-Gates aus §2b; externe Referenzen, z. B. Prozess-IDs, als Hinweis statt Fehler).
3. **Stufe 2 vorbereiten, nicht bauen:** Anlieferungs-Zone mit `code/`-Unterordner + eigener
   PLAN-Meilenstein „erst nach Freigabe" + Kartierungs-Notiz als erstes Gate dort.
4. Erwartung managen: Der Pilot beweist den Workflow an Daten; die Code-Arbeit kommt, wenn die
   Freigabe da ist.

Verknüpft: [[index]] · [[gehirn-um-bestehende-pipeline-scaffold]]
