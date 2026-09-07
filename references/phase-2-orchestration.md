# Phase 2 — Orchestrierung & Modell-Routing

**Ziel:** Den Bau so aufsetzen, dass **Opus orchestriert** und Routine an **Sonnet-Subagenten**
delegiert wird — mit Verifikations-Gates, die bei Bedarf auf Opus eskalieren. Das ist die
"Hierarchie für das Können". *(Sonnet 5 erreicht bei Coding nahezu Opus-Qualität — die Delegations-
Schwelle darf großzügiger sein als früher; Modell-Stand + Aliasse-Regel: `references/capability-rubric.md`.)*

## Rollen
- **Orchestrator = Haupt-Loop (`opus` → Opus 5, Stand 2026-09-07).** Plant, zerlegt, delegiert, **verifiziert**,
  trifft Entscheidungen, schreibt Lessons. Behält den Überblick — füllt sein Kontextfenster nicht mit
  Detailarbeit, die ein Subagent erledigen kann.
- **Subagenten = delegierte Tasks.** Per Task-/Agent-Tool gespawnt, **Modell pro Task wählbar** (im
  Frontmatter **nur Aliasse** — sie folgen dem jeweils aktuellen Modell):
  - `sonnet` (→ Sonnet 5) → gut spezifizierte Routine UND normales Coding (Boilerplate, mechanische Edits, Recherche, Tests, Standard-Features).
  - `opus` (→ Opus 5) → schwierige/mehrdeutige/risikoreiche Tasks oder **Eskalation** nach Gate-Fail.
  - `haiku` (→ Haiku 4.5) → sehr einfache, hochvolumige Mini-Tasks (optional).

> Der Haupt-Loop kann sein eigenes Modell nicht mitten im Task wechseln. Routing passiert deshalb über
> **Subagenten mit Modell-Override** + die Entscheidung des Orchestrators, was er selbst (Opus) macht
> vs. delegiert.

## Routing-Entscheidung (pro Subtask)
Nutze `references/capability-rubric.md`. Kurzform:
0. **Wenige Tool-Calls** (ein paar Reads, eine Handvoll Edits, klarer Verify)? → **selbst machen.**
   Ein Subagent kostet Kontextaufbau + Bericht; Opus 5 delegiert von sich aus zu bereitwillig
   (`references/prompting-claude-5.md` §5).
1. **Größeres, klar spezifiziertes, mechanisches Stück mit niedrigem Risiko**? → **Sonnet-Subagent**.
2. **Mehrdeutig, architektonisch, sicherheitskritisch, viel Kontext nötig**? → **Opus** (selbst oder Opus-Subagent).
3. **Trivial & repetitiv in Masse**? → ggf. **Haiku**.
Delegations-Prompt immer mit **Zweck** („wofür, für wen, was das Ergebnis ermöglicht") + Auftrag + Gate +
Dateien + Lessons — einmal präzise, nicht nachbriefen; delegierte Ergebnisse nicht neu herleiten.

## Verifikations-Gate (der Eskalations-Auslöser)
Nach **jedem** delegierten Subtask prüft der Orchestrator das Ergebnis gegen das in Phase 1 definierte
Gate. Mögliche Checks (projektabhängig):
- baut/kompiliert? · Tests grün? · Lint/Typecheck sauber? · kurzer **Review-Subagent** (frischer Blick)? · läuft/rendert es wie erwartet?

**Eskalations-Regel:**
- Gate **bestanden** → Ergebnis übernehmen, Fortschritt in `PLAN.md` markieren, **committen**.
- Gate **gescheitert** → **erst Triage** (Hill-Climbing, V2): Root-Cause bestimmen, bevor neu
  gewürfelt wird — typische Klassen: (a) Modell fehlt ein Tool für die Arbeit, (b) Output-Struktur
  nicht durchgesetzt (Subagent→Orchestrator), (c) Widerspruch/Verschmutzung im Kontext.
  Dann denselben Subtask **auf Opus** neu laufen lassen (mit Fehler + Root-Cause als Kontext).
- Scheitert es **zweimal** → anhalten, Mensch informieren, in `vault/lessons/` festhalten (Phase 3).
- Methodik-Vertiefung (Grader, Judge-Regeln, QA-Loop, Eval-Ausbau): `references/evals.md`.

Faustregel: **Effizienz vor roher Power** — erst Sonnet versuchen, nur bei echtem Bedarf Opus. (Mehr
Turns mit billigem Modell sind ok, solange Qualität/Tokens stimmen.)

## Review-Subagent (zweiter Blick)
Wer Code schreibt, soll ihn nicht selbst reviewen. Für **nicht-triviale** Änderungen einen
**Review-Subagent** (ohne Autor-Kontext) drüberschauen lassen — Bug-Hunt-Haltung ("nimm an, es gibt
Probleme, finde sie"), nicht Bestätigung. Triviale Schritte: deterministischer Verify reicht (Opus 5
verifiziert ohnehin selbst; ein Reviewer je Mini-Schritt ist Über-Verifikation).
- **Coverage zuerst, Filtern danach:** Der Reviewer meldet **alle** Befunde mit Schwere (`GATE` /
  `RISIKO` / `STIL`) und Konfidenz; das Verdict zählt nur `GATE`. Grund: „melde nur Korrektheits-
  Probleme" lässt Claude 5 echte Bugs unter der Schwelle **still weg** (Recall sinkt). Kein
  Over-Engineering entsteht trotzdem — der Orchestrator handelt auf `STIL` nicht.
- Einstellung: `model: opus`, `effort: max`, **read-only** `tools: Read, Grep, Glob, Bash` (kann nicht editieren).
- Prompt-Stil aller Agents/Commands: `references/prompting-claude-5.md` (Ziel + Grenzen + Grund statt
  Choreografie und Druck-Sprache).

## Agent-Roster (schlank halten)
Lege nur an, was wiederkehrt. Typische sinnvolle Rollen (Modell + Effort):
- **builder** — setzt klar spezifizierte Schritte um. `model: sonnet`, `effort: high`.
- **reviewer** — adversarialer Review/Verifikation (braucht am meisten Denkleistung). `model: opus`, `effort: max`, read-only `tools`.
- **researcher** — sucht Referenzen/Doku, parallelisierbar. `model: sonnet` (oder `haiku`), `effort: high`.
- (Projektabhängig weitere, z. B. **art/asset-helper** bei Spielen.)

Definitionen kommen in `<projekt>/.claude/agents/` (eine Datei pro Agent). **Agent-Frontmatter
(technische Constraint-Durchsetzung):** `name`, `description`, `model`, **`effort`**
(`low/medium/high/xhigh/max` — überschreibt Session-Effort), **`tools:`** (Allowlist) bzw.
`disallowedTools:`. Body = rollen-spezifische Regeln. **Beispiel-Vorlagen:**
`templates/agents/builder.md` + `reviewer.md` → in den Zielordner nach `.claude/agents/` kopieren &
anpassen. Default-Effort `high`, Review → `max`; bei Coding-lastigen Buildern ist `xhigh` legitim
(Opus 5/Sonnet 5). Wenige, scharf umrissen. **Bereichs-Konventionen** (Frontend/Backend/Datenzone) nicht
in die Agent-Datei, sondern als path-scoped **`.claude/rules/`** (`power-features.md` §4b) — laden nur, wenn
Claude dort arbeitet.

**Kontext-Hygiene bei Delegation (wichtig):** Gib jedem Subagenten **nur** seinen Auftrag + die für
**seine Rolle / `area`** relevanten Regeln, Lessons und Dateien — **nicht** den ganzen Vault, alle
Lessons oder die komplette Historie. Projektweite Regeln stehen in der `CLAUDE.md`, rollen-spezifische
in der jeweiligen `agents/<name>.md`, Lessons sind per `area:` skopt.
Details: `references/skills-and-agents.md` §5b.

**Rückgabe-Vertrag (F2-Schutz):** Der **Kommunikationsbruch Subagent↔Orchestrator ist die häufigste
Fehlerquelle** (V2). Darum verlangt jede Delegation das Pflichtformat: **Geändert · Verifiziert
(Befehl + Ergebnis wörtlich) · Annahmen · Offenes** (steht in den Agent-Templates). Der Orchestrator
akzeptiert kein „done" ohne diese vier Punkte.

**Parallelisierung (wenn Schritte unabhängig sind):** mehrere Builder gleichzeitig nur mit
**`isolation: worktree`** im Agent-Frontmatter (eigener Git-Worktree je Agent → keine
Dateikonflikte). Recherche parallelisiert sich gefahrlos (read-only `researcher`).

## Arbeitsweise: Explore → Plan → Code (Kontext sauber halten)
- Bei unklarem/mehrdateiigem Schritt zuerst im **Plan-Mode** erkunden & planen (read-only), dann umsetzen.
  Kleine, klare Fixes direkt (kein Plan-Overhead).
- **`/clear`** zwischen unzusammenhängenden Tasks; nach 2 erfolglosen Korrekturen → `/clear` + besserer
  Prompt. Große Recherche in **Subagenten** auslagern (eigener Kontext).

## Output Phase 2
- Routing-Policy + Gate sind in der Projekt-`CLAUDE.md` dokumentiert (Template hat einen Abschnitt dafür).
- Agent-Roster (falls nötig) angelegt; `.claude/commands/` (next/gate/…) liegen bereit — **`/next`
  ist die operative Schleife** dieses ganzen Abschnitts (Schritt → Routing → Gate → Commit → Vault).
- Dann zu Phase 3 (Memory) und an die Umsetzung des `PLAN.md` (Schritt für Schritt, jeder mit Gate).
