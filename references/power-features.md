# Claude-Code-Power-Features (verifiziert 2026-07-02, Claude Code v2.1.198)

> Operative Referenz für das Scaffolding: **welche Claude-Code-Mechanik wofür**, mit korrekter Syntax.
> Das hier nutzen <1 % der Nutzer — genau deshalb steht es hier. Beim Aufsetzen gezielt einsetzen,
> nicht alles auf einmal (Simplicity First).

## 1) Hooks (`.claude/settings.json`) — Automation, die NICHT vom Modell abhängt
Hooks sind Shell-Befehle, die der Harness bei Events ausführt — deterministisch, im Gegensatz zu
Prompts. **Wichtigste Events:** `PreToolUse` (kann blocken), `PostToolUse`, `UserPromptSubmit`,
`SessionStart`, `Stop`, `SubagentStop`, `PreCompact`.

- **Matcher:** Tool-Namen als Regex/Pipe: `"Edit|Write"`, `"Bash"`, `"mcp__.*"`.
- **Blocken:** Exit-Code `2` → Aktion wird verhindert, stderr geht als Feedback an Claude.
  Alternativ JSON auf stdout: `{"hookSpecificOutput":{"permissionDecision":"deny"}}` (`allow|deny|ask`).
- **Kontext einspeisen:** stdout von `SessionStart`/`UserPromptSubmit`-Hooks landet im Kontext.
- **Windows:** Befehle laufen über die System-Shell → PowerShell-kompatibel formulieren.

```jsonc
// Formatter nach jedem Edit/Write (Befehl projektspezifisch):
"hooks": { "PostToolUse": [ { "matcher": "Edit|Write",
  "hooks": [ { "type": "command", "command": "<formatter-befehl>" } ] } ] }
```
Sinnvolle Projekt-Hooks: **Auto-Format** (PostToolUse), **Schutz** sensibler Dateien (PreToolUse,
exit 2), **SessionStart-Kontext** (z. B. aktuellen PLAN-Schritt ausgeben). Secrets blockt man
zusätzlich über `permissions.deny` (§4) — doppelter Boden.

## 2) Slash-Commands (`.claude/commands/*.md`) — wiederholbare Workflows als Datei
Ein Command = Markdown-Prompt, den der User mit `/name` startet. **Das ist der Hebel, um die
Arbeitsschleife des Projekts (nächster Schritt → Gate → Lesson) reproduzierbar zu machen.**
- Dateiname = Command-Name (`next.md` → `/next`). Unterordner gruppieren.
- **Frontmatter:** `description` (Pflichtgefühl: präzise!), `argument-hint`, `allowed-tools`,
  `model`, `effort`, `context: fork` (+ `agent:`) für Ausführung als Subagent.
- **`$ARGUMENTS`** (alle Argumente), `$1`/`$2` positional.
- **`` !`befehl` ``** im Body wird VOR dem Prompt ausgeführt, Output ersetzt die Stelle
  (z. B. `` !`git diff HEAD` `` → Diff steht im Prompt). `@datei` bettet Dateiinhalt ein.
- Command vs. Skill: **Command = User stößt Workflow an** · **Skill = Claude zieht Wissen selbst**.

## 3) Subagenten-Frontmatter (`.claude/agents/*.md`) — vollständige Feldliste
`name`, `description` (steuert Auto-Delegation!), `model` (`sonnet|opus|haiku|inherit`oder volle ID),
`effort` (`low|medium|high|xhigh|max`), `tools` (Allowlist) / `disallowedTools`,
`maxTurns` (Runden-Limit — ⚠️ Enforcement aktuell lückenhaft, bekannter Bug; nicht als hartes Gate
verlassen), `skills` (Skills vorladen), `memory` (`user|project|local` — persistentes
Agenten-Gedächtnis), `background: true` (läuft im Hintergrund), `isolation: worktree`
(eigener Git-Worktree → parallele Builder kollidieren nicht), `permissionMode`.
- **Nested Subagents** (bis 5 Ebenen) sind inzwischen möglich; sparsam nutzen (Kontext-Hygiene).
- Constraints **technisch** durchsetzen (Reviewer: `tools: Read, Grep, Glob, Bash` = kann nicht editieren).
- Agents-Ordner wird **rekursiv** gescannt (`.claude/agents/review/…` ok).

## 4) Settings & Permissions (`.claude/settings.json`) — weniger Prompts, mehr Sicherheit
Präzedenz: `settings.local.json` (persönlich, gitignored) > Projekt `settings.json` > `~/.claude/settings.json`.
```jsonc
"permissions": {
  "allow": [ "Bash(npm run test*)", "Bash(npm run build*)" ],   // Gate-Befehle freigeben → autonomer Lauf
  "deny":  [ "Read(.env*)", "Read(**/secrets/**)" ]             // Secrets hart sperren
}
```
- Patterns: `Bash(exakter-befehl)`, `Bash(prefix *)`, `Read/Write(glob)`.
- `additionalDirectories` für Zugriffe außerhalb des Projektordners.
- **Built-in `/fewer-permission-prompts`**: scannt Transkripte und schlägt eine Allowlist vor —
  dem User nach den ersten 1–2 Sessions empfehlen.
- Sandbox-Bash existiert (`sandbox.enabled`, Linux-Container/WSL2) — nur erwähnen, wenn gefragt.

## 5) CLAUDE.md-Mechanik
- **`@imports`**: `@pfad/zur/datei.md` in CLAUDE.md lädt Dateien beim Start (max. 4 Ebenen tief).
  Sparsam — Importe kosten immer Kontext. Gut für: kurze Konventionsdatei. Schlecht für: ganze Vaults.
- **`CLAUDE.local.md`** = persönliche Projekt-Notizen (auto-gitignored). **`~/.claude/CLAUDE.md`** = global.
- **Nested:** `unterordner/CLAUDE.md` wird on-demand geladen, wenn Claude dort arbeitet — gut für
  Monorepos/große Projekte (Bereichs-Regeln nur im Bereich).
- `/memory` zeigt/verwaltet alles Geladene; `/init` generiert eine CLAUDE.md aus dem Codebestand.

## 6) Sessions, Checkpoints, Kontext
- **Checkpoints:** `Esc Esc` bzw. `/rewind` → zu früherem Zustand zurück (Code + Konversation).
  Ergänzt Git, ersetzt es nicht.
- `claude --continue` / `--resume` nimmt Sessions wieder auf.
- `/clear` (Reset) vs. `/compact <Fokus>` (verdichten); `/context` zeigt Kontext-Verbrauch.
- **Git ist das eigentliche Sicherheitsnetz:** Repo beim Scaffold initialisieren, **Commit nach jedem
  bestandenen Gate** = billiges Rollback + sauberes Diff für Reviews.

## 7) Headless & CI — Gates ohne Menschen
- `claude -p "prompt"` = nicht-interaktiv. Flags: `--output-format json|stream-json`,
  `--allowedTools`, `--permission-mode`, `--max-turns`, `--append-system-prompt`.
- Damit lassen sich **Gate-Läufe in CI** fahren (z. B. nightly `verify` + Report) und das
  „3-Oberflächen"-Prinzip aus V6 erfüllen: human / agent-first / **headless**.
- GitHub: `@claude`-Mentions via Claude-GitHub-App/Action für PR-Reviews.

## 8) Parallelität
- **`claude --worktree`**: Session in eigenem Git-Worktree (isolierte Edits, Auto-Cleanup).
- Subagent-Frontmatter `isolation: worktree` für parallele Builder ohne Dateikonflikte.
- `Ctrl+B`: laufenden Task in den Hintergrund; Dev-Server etc. als Background-Task starten.

## 9) Denkleistung & Modi
- **`ultrathink`** als Wort im Prompt → maximales Nachdenken für DIESEN einen Schritt
  (punktueller Boost ohne Effort-Umstellung).
- `/effort low–max` (Projekt-Default: `high`; Review `max`; **Coding/Agentic auf Opus 4.8/Sonnet 5:
  `xhigh` ist ok und offiziell empfohlen** — die alte „xhigh meiden"-Regel ist überholt.
  Fable 5: bei `high` starten).
- **`/model opusplan`**: Opus **plant** (Plan-Mode), Sonnet **führt aus** — eingebautes
  Zwei-Modell-Routing, passt exakt zu unserer Orchestrierung. Als Option im Projekt nennen.
- `/fast on|off` (Fast Mode, Opus 4.8): ~2× Kosten für ~2,5× Output-Speed — für Spec-/Design-Iteration.
- `/goal <ziel>`: persistentes Ziel, Claude arbeitet bis erfüllt (`/goal clear` beendet).
- Auto Mode (Shift+Tab cyclen) für autonome Läufe — Empfehlung der Anthropic-Teams.

## 9b) Multi-Agent-Orchestrierung im Harness (neu seit ~Juli 2026)
- **Dynamic Workflows** (Opus 4.8+/Fable): User sagt „run a workflow" oder nutzt das Stichwort
  **`ultracode`** → Claude orchestriert 10–100+ Subagenten skriptgesteuert (Fan-out, Verify-Panels,
  Pipelines); `/workflows` zeigt laufende Runs. **Explizites Opt-in nötig** (Token-Kosten!) —
  beim Scaffolding als Option für große Migrations-/Audit-Aufgaben erwähnen, nicht als Default.
  Achtung: `ultracode` ist KEIN Effort-Level, sondern koppelt `xhigh` + Multi-Agent-Workflows.
- **Agent Teams** (experimentell, `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`): benannte Teammates
  per `Agent(name:…)`. Noch nicht in Scaffolds verdrahten — erst beobachten.
- **Background-Sessions:** `claude --bg` bzw. `background: true` im Agent-Frontmatter; `/resume`
  listet sie. Für lange Gate-/Verify-Läufe neben interaktiver Arbeit.

## 10) MCP — zuletzt in der Hierarchie, aber richtig
Projekt-Config in **`.mcp.json`** (ins Git) oder via `claude mcp add`:
```json
{ "mcpServers": { "playwright": { "type": "stdio", "command": "npx",
  "args": ["-y", "@playwright/mcp@latest"] } } }
```
- **Playwright MCP** ist der eine MCP, der sich bei UI-Projekten fast immer lohnt
  (Claude klickt/screenshottet die eigene App → agent-native Verifikation, V6).
- Sonst gilt die Tool-Hierarchie: Primitives → Custom → MCP → Code-statt-MCP.

## 11) Built-ins nutzen statt selbst bauen (Skill-Finder-Stufe 0)
Vor JEDEM Eigenbau prüfen — das liefert Claude Code schon mit:
| Built-in | Zweck |
|---|---|
| `/code-review [low–max]` | Review des Diffs/Branches (Bugs, Vereinfachung); `--fix` wendet an, `--comment` postet in PR |
| `/code-review ultra` | Cloud-Multi-Agent-Review des Branches/PRs (Research Preview, ~$5–20/Review, 5–10 Min) — für kritische Gates |
| `/security-review` | Security-Review der anstehenden Änderungen |
| `/simplify` | Reuse-/Vereinfachungs-Pass über geänderten Code |
| `/verify` · `/run` | App wirklich starten & Verhalten prüfen (nicht nur Tests) |
| `/deep-research` | Multi-Quellen-Recherche mit Verifikation |
| `/fewer-permission-prompts` | Allowlist aus echten Sessions generieren |
| `/loop` · `/schedule` | wiederkehrende Läufe / geplante Cloud-Agenten |
| `/init` · `/review` | CLAUDE.md generieren · PR-Review |

Eigener Reviewer-Agent bleibt sinnvoll (projektspezifisches Gate); für allgemeine Reviews
zusätzlich `/code-review` empfehlen.

## 12) Plugins (nur Hinweis)
Plugins bündeln Commands/Agents/Skills/Hooks/MCP als installierbares Paket (`/plugin`,
Marketplaces). Relevant, wenn ein bewährtes Projekt-Setup **teilbar** gemacht werden soll —
der natürliche End-Ausbau dieses Prompt Masters.
