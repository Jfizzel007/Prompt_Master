---
area: scaffold
tags: [progressive-disclosure, werkzeug-selbstbau, rendern, darstellung, abhaengigkeiten, simplicity]
---

# Meta-Lesson: Schwere Darstellungs-/Render-Werkzeuge nicht vorab einbauen — Agent baut sie on-demand selbst

- **Datum:** 2026-06-23
- **Lauf:** Checklisten-Werkzeug (BPMN-Schaubilder)
- **Signalquelle:** Anforderung nach der Übergabe (Agent soll das Werkzeug bei Bedarf selbst beschaffen)

## Was passierte
Der User wollte BPMN nicht nur als `.bpmn`, sondern auch **als Bild sehen**. Naheliegend wäre gewesen,
einen schweren Renderer (puppeteer/chromium via `bpmn-to-image`, ~Hunderte MB) **fest ins Scaffold** zu
ziehen. Stattdessen habe ich (1) die **Umgebung vorab geprüft** (`node -v`, `npx`, `Pillow`, `cairosvg`
— alle vorhanden) und (2) den erzeugten Agenten **per Command/CLAUDE.md befähigt, sich das Render-
Werkzeug bei Bedarf selbst zu bauen/installieren** (bevorzugt `npx bpmn-to-image`, Fallback SVG→cairosvg),
es **mit Verify** zu prüfen und **dauerhaft in `tools/` aufzunehmen**. Drei Darstellungs-Stufen:
ASCII-Vorschau (immer) · `.bpmn` im Tool (bearbeiten) · gerendertes PNG/SVG (on demand).

## Ursache
Reflex „Fähigkeit = jetzt alles fertig bauen" kollidiert mit **Simplicity First / Progressive
Disclosure**: ungenutzte Schwergewichts-Abhängigkeiten blähen das Scaffold und veralten. Die Methodik
nennt Skill-/Tool-Selbstbau, aber nicht explizit für **optionale Darstellungs-/Render-Schritte**.

## Künftig besser (konkrete Regel)
Optionale/schwere **Darstellungs-/Render-Fähigkeiten** nicht vorab installieren. Stattdessen: (1) die
**Umgebung beim Scaffold prüfen**, damit die Instruktion realistisch ist (sonst „bau dir X" ins Leere);
(2) dem erzeugten Agenten **explizit erlauben/auftragen, das Werkzeug bei erster Nutzung selbst zu
beschaffen** — mit **Verify** (Output existiert/stimmt) und **Persistenz in `tools/`** (nicht jedes Mal
neu). Mehrstufig anbieten (leichteste Stufe ohne Abhängigkeit zuerst, z. B. ASCII/Tool-Hinweis).

Verknüpft: [[index]] · [[verwandte-faehigkeit-an-domaenengehirn-andocken]]
