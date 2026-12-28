---
area: intake
tags: [kommunikation, entscheidungen, erklaeren, analogie, beispiel]
---

# Meta-Lesson: Technische Trade-off-Entscheidungen mit Beispiel + Analogie erklären, nicht abstrakt

- **Datum:** 2026-06-22
- **Lauf:** Datenprüf-Agent (Werkzeug-Agent um fertige Python-Pipeline)
- **Signalquelle:** User-Feedback

## Was passierte
Eine DRY-Entscheidung (gemeinsames Schema-Modul ja/nein) wurde zuerst **abstrakt** erklärt („bewegliche
Teile", drei Prinzipien). Das half bei der Abwägung nicht. Klar wurde sie erst mit einem **konkreten
Code-Beispiel** aus dem Projekt (doppelte Spaltennamen in Schema und Mapping) plus einer
**Domänen-Analogie**.

## Ursache
`references/phase-0-intake.md` gibt Muster fürs **Fragen** (offen, pairwise), aber keinen Hinweis, wie
der Prompt Master eine **erklärungsbedürftige Entscheidung** vermittelt. Default war „Prinzipien
aufzählen" — als Entscheidungsgrundlage zu abstrakt.

## Künftig besser (konkrete Regel)
Muss dem User ein technischer Trade-off erklärt werden → **sofort konkret**: (1) Beispiel aus seinem
**eigenen** Material (Code/Daten/Spalten), (2) eine **Analogie aus seiner Domäne**, (3) abstrakte
Prinzipien nur als kurze Ergänzung. Nicht mit den Prinzipien starten.
→ **Sofort-Fix-Kandidat:** ein Satz im Abschnitt „Stil" von `phase-0-intake.md`.

Verknüpft: [[index]]
