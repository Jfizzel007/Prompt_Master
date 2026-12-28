---
area: scaffold
tags: [mcp, agents, art-pipeline, secrets, pixellab]
---

# Meta-Lesson: Tool-/MCP-Abhängigkeiten pro Projekt verdrahten (nicht globale Verfügbarkeit annehmen)

- **Datum:** 2026-06-18
- **Lauf:** IDLE Game (Godot-Idle-RPG, Desktop)
- **Signalquelle:** User-Feedback (stärkstes Signal)

## Was passierte
Der Scaffold delegierte die gesamte Pixel-Art an den Agent `pixellab-meister` (PixelLab-MCP) und nannte
das in `CLAUDE.md` als gesetzt — ohne zu prüfen, ob das **PixelLab-MCP im Zielprojekt überhaupt
verbunden** ist. Tatsächlich war es nur in der `.mcp.json` eines **anderen** Projekts konfiguriert,
nicht global. Erst eine Rückfrage nach der Übergabe zeigte, dass der Art-Pipeline-Agent im neuen Projekt nur den REST-Fallback gehabt hätte.

## Ursache
In Phase 1/2 fehlt ein **Verfügbarkeits-Check für Tool-Abhängigkeiten**. `references/skills-and-agents.md`
und `phase-1-scaffold.md` sagen „nutze vorhandene Agents/MCPs", prüfen aber nicht, ob das vom Agent
benötigte **MCP im Zielordner** verbunden ist. MCP-Server sind in Claude Code **pro Projekt**
(`<projekt>/.mcp.json`), nicht automatisch global — ein global wirkender Agent (`pixellab-meister`)
heißt NICHT, dass sein MCP überall verbunden ist.

## Künftig besser (konkrete Regel)
0. **CONSENT ZUERST (wichtigster Punkt — User-Korrektur):** **Nicht** ungefragt die Maschine/Configs
   des Users oder gar **andere Projekte** durchsuchen. Wenn die Pipeline ein MCP braucht, **fragen** und
   den **Weg vom User wählen lassen**:
   - *suchen* — „Darf ich nach einer vorhandenen MCP-Config suchen?"
   - *schicken* — „Möchtest du mir die Config/den Zugang schicken?"
   - *einrichten* — „Soll ich es für den Zielordner einrichten (`.mcp.json`, `${ENV}`-Token, gitignored)?"
   - *vertagen* — „Oder nur als TODO in die `PLAN.md` des Zielordners schreiben, damit du/die spätere
     Session es macht?"
   - *nichts* — REST-Fallback / später.
   Grund: Übergabe an Dritte — deren Daten/Configs sind tabu ohne ausdrückliches OK.
1. **Erst nach OK prüfen** (per `claude mcp list` bzw. der vom User freigegebenen Quelle): Welche MCPs
   braucht die Pipeline (z. B. PixelLab für Art)? Sind sie für den Zielordner verbunden?
2. **Fehlt eins → nur auf dem gewählten Weg** `<projekt>/.mcp.json` anlegen (oder TODO in PLAN.md) und
   im Smoke-Test mit abdecken.
3. **Secrets-Regel (hart):** Tokens **nie** inline in die git-getrackte `.mcp.json`. Stattdessen
   `${ENV_VAR}`-Expansion (`"Authorization": "Bearer ${PIXELLAB_API_KEY}"`) + `.mcp.json` in
   `.gitignore`. (Im Lauf hat der Auto-Mode-Classifier das inline-Token zu Recht geblockt — objektives
   Signal.) Dem User den `setx VAR "<token>"`-Schritt nennen + Hinweis, dass Claude Code beim Start
   fragt, ob Projekt-MCP-Server aktiviert werden sollen → bestätigen.
4. **EINGEBAUT (2026-06-18):** als Schritt in `references/phase-1-scaffold.md` §6 und Checklistenpunkt
   im Smoke-Test (`references/self-improvement.md`).

Verknüpft: [[index]]
