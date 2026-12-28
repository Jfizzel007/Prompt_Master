---
area: intake
tags: [guardrails, charakter, zweck, kundengerichtet, explorativ, datenschutz]
---

# Meta-Lesson: Härtegrad/Guardrails richten sich nach dem ZWECK, nicht nach dem Code

- **Datum:** 2026-06-22
- **Lauf:** Analyse-Agent für anonymisierte Daten (2. Projekt der Session)
- **Signalquelle:** Selbst-Retro + User-Feedback

## Was passierte
Zwei Projekte derselben Session nutzten teils **denselben Code-Bestand** (Anonymisierer, Datenvorlage),
brauchten aber **gegensätzliche Charaktere**:
- **Projekt 1** (kundengerichteter Bericht): **HART** — „Skript = Wahrheit, Agent = nur Erklärer, erfindet
  nichts" (Belastbarkeit nach außen, Treue-Gate).
- **Projekt 2** (interne, tiefe Analyse): **WEICH** — „Agent = eigenständiger Analyst, Code = Werkzeug";
  nur der **Datenschutz** blieb hart.

## Ursache / Erkenntnis
Der richtige Härtegrad ergibt sich aus dem **Zweck des Outputs**, nicht aus dem Code:
- Output geht an **Dritte / muss belastbar** sein → **hart** (Treue-Gates, „nichts erfinden").
- Output ist **interne, explorative** Analyse → **weich** (Agent darf selbst urteilen) + **Code als
  Werkzeug** für die Genauigkeit (löst den Schein-Widerspruch „flexibel" vs. „lückenlos genau").
- Ein **einzelner harter Guardrail** (hier Datenschutz: nie `schluessel.json`) kann unabhängig davon bestehen bleiben.

## Künftig besser (konkrete Regel)
Im Intake aktiv klären: Ist der Output **kundengerichtet/belastbar** (→ harte Treue-Guardrails) oder
**intern/explorativ** (→ weicher, eigenständiger Analyst + Code als Werkzeug)? Den Härtegrad **bewusst**
danach wählen — und punktuelle harte Guardrails (Datenschutz, „nie ändern") separat davon setzen.

Verknüpft: [[index]] · [[gehirn-um-bestehende-pipeline-scaffold]]
