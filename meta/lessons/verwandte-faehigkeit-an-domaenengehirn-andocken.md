---
area: scaffold
tags: [erweiterung, geteiltes-domaenengehirn, sibling-faehigkeit, struktur-gate, bpmn, xml, scope]
---

# Meta-Lesson: Verwandte Ausgabe-Fähigkeit ans bestehende Domänengehirn andocken (kein zweites Projekt)

- **Datum:** 2026-06-23
- **Lauf:** Checklisten-Werkzeug (nach Übergabe: BPMN-Prozess-Schaubilder nachgerüstet)
- **Signalquelle:** User-Wunsch im Anschluss + Selbst-Retro

## Was passierte
Nach Fertigstellung wollte der User eine **zweite Ausgabe-Art** — BPMN-2.0-Prozess-Schaubilder. Erste Versuchung: ein **eigenes Projekt** aufsetzen. Richtig war aber **andocken**:
Das BPMN zieht aus **demselben** Domänenwissen wie die Checklisten (`vault/branchen/`) und unterliegt **denselben Guardrails** (keine erfundenen Fakten). Also: ein
neuer Command `/prozess` + ein **eigenes deterministisches Struktur-Gate** (`tools/bpmn_check.py`) +
ein Muster (`beispiele/…bpmn`) ins **bestehende** Projekt — kein zweites Gehirn, keine Wissens-Dublette.

## Ursache
`references/`-Methodik ist auf **ein** Projekt pro Lauf ausgelegt; es fehlt die Leitplanke für
„**verwandte Ausgabe-Fähigkeit zu einem bereits erzeugten Projekt hinzufügen**". Default-Reflex wäre
ein neues Scaffold gewesen — was die Domänen-Wissensbasis gespalten und den Pflegeaufwand verdoppelt hätte.

## Künftig besser (konkrete Regel)
Will der User eine **weitere Ausgabe-Art**, die **dasselbe Domänenwissen + dieselben Guardrails** nutzt:
**andocken statt neu scaffolden** — neuer Command + **eigenes deterministisches Gate** für das neue
Artefakt + Muster-Datei, Wissensbasis (`vault/`) **wiederverwenden**. Nur wenn Wissen/Guardrails
wirklich disjunkt sind, ein eigenes Projekt.

**Abgrenzung (Gegenbeispiel, 2026-06-27):** Bei der **Datencheck-Pipeline** (KI prüft Daten gegen
die Checkliste) war das **separate** Projekt richtig — obwohl sie die Checkliste teilt: Es ist ein
**anderer Workflow** (Daten *prüfen* statt Checklisten *bauen*) mit **anderen Guardrails** (Datenschutz/
Schlüssel statt Excel-Integrität) und **anderer Maschinerie** (Anonymisierung/Pipeline). Faustregel:
**gleicher Workflow + gleiche Guardrails → andocken; anderer Workflow/Guardrails → separates Projekt**
(geteilte Artefakte wie die Checkliste werden dann hineinkopiert, nicht das ganze Gehirn).
**Nebenbefund (Gate-Verallgemeinerung):** Das „Struktur-Integritäts-Gate" aus
[[integritaets-gate-fuer-office-binaer-bestand]] trägt nicht nur für Office-Binär, sondern auch für
**strukturierte Text-/XML-Artefakte, die das Projekt erzeugt** (BPMN/SVG/JSON): wohlgeformt · interne
Referenzen gehen auf · Pflicht-Struktur vorhanden (z. B. BPMN-DI/Layout).

Verknüpft: [[index]] · [[integritaets-gate-fuer-office-binaer-bestand]] · [[gehirn-um-bestehende-pipeline-scaffold]]
