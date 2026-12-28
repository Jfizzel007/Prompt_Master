---
area: general
tags: [readme, mermaid, github, render-check, doku]
---

# Meta-Lesson: Mermaid-Diagramme vor dem Push durch den Renderer schicken

- **Datum:** 2026-09-08
- **Lauf:** README-Überarbeitung des Prompt-Master-Repos
- **Signalquelle:** User-Feedback (Darstellung auf GitHub: „Unable to render rich display")

## Was passierte
Ein Knoten-Label enthielt „eingebaut" mit geradem Anführungszeichen; GitHub-Mermaid las es als Syntax und
zeigte statt des Diagramms eine Fehlermeldung — ausgerechnet im Abschnitt, der die Lernschleife zeigen soll.

## Ursache
Markdown lesen ≠ Diagramm rendern. Mermaid ist empfindlich gegen Anführungszeichen, `\n` und Sonderzeichen in
ungequoteten Labels.

## Künftig besser (konkrete Regel)
1. Labels immer in `"…"`, keine Anführungszeichen im Label, Zeilenumbruch als `<br/>`.
2. Vor dem Push jedes Diagramm mit `npx -y -p @mermaid-js/mermaid-cli mmdc -i d.mmd -o d.svg` rendern;
   gehört in den Smoke-Test, wenn ein Repo eine README mit Diagrammen bekommt.

Verknüpft: [[index]]
