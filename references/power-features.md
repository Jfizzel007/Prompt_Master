# Claude-Code-Power-Features (verifiziert 2026-09-07 — Harness-Bundle v2.1.258, neuester Release v2.1.263)

> Operative Referenz für das Scaffolding: **welche Claude-Code-Mechanik wofür**, mit korrekter Syntax.
> Das hier nutzen <1 % der Nutzer — genau deshalb steht es hier. Beim Aufsetzen gezielt einsetzen,
> nicht alles auf einmal (Simplicity First). Quellen: code.claude.com/docs (hooks · sub-agents · memory ·
> permission-modes · model-config · workflows · artifacts · routines · slack · changelog).
> **Versionsstempel:** „Harness-Bundle" = die Version, in der der Prompt Master tatsächlich läuft (Pfad
> `…/bundled-skills/<version>/`); das `claude`-Binary im PATH kann davon abweichen.

## 1) Hooks (`.claude/settings.json`) — Automation, die NICHT vom Modell abhängt
Hooks sind Shell-Befehle, die der Harness bei Events ausführt — deterministisch, im Gegensatz zu
Prompts. **Wichtigste Events:** `PreToolUse` (kann blocken), `PostToolUse`, `UserPromptSubmit`,
`SessionStart`, `SessionEnd`, `Stop`, `SubagentStart`/`SubagentStop`, `PreCompact`/`PostCompact`,
`Notification`, `PermissionRequest`, `PreModelSwitch`/`PostModelSwitch`, `InstructionsLoaded` (loggt, welche
CLAUDE.md/Rules geladen wurden — Debug-Hilfe). Die vollständige Liste (>30 Events) steht in der Hooks-Doku;
nicht auswendig lernen, sondern nachschlagen.

- **Hook-Typen:** `command` (Shell, Standard) · `prompt` (einmalige Modell-Bewertung) · `agent` (Subagent mit
  bis zu 50 Tool-Runden, 60 s Timeout, strukturierte Entscheidung — experimentell) · `http` · `mcp_tool`.
- **Matcher:** Tool-Namen als Regex/Pipe: `"Edit|Write"`, `"Bash"`, `"mcp__.*"`.
- **Blocken:** Exit-Code `2` → Aktion wird verhindert, stderr geht als Feedback an Claude.
  Alternativ JSON auf stdout: `{"hookSpecificOutput":{"permissionDecision":"deny"}}` (`allow|deny|ask`).
- **Kontext einspeisen:** stdout von `SessionStart`/`UserPromptSubmit`-Hooks landet im Kontext.
- **Windows:** Befehle laufen über die System-Shell → PowerShell-kompatibel formulieren.
- Hooks lassen sich auch **im Agent-Frontmatter** (`hooks:`) scoped je Subagent definieren (§3).

```jsonc
// Formatter nach jedem Edit/Write (Befehl projektspezifisch):
"hooks": { "PostToolUse": [ { "matcher": "Edit|Write",
  "hooks": [ { "type": "command", "command": "<formatter-befehl>" } ] } ] }
```
Sinnvolle Projekt-Hooks: **Auto-Format** (PostToolUse), **Schutz** sensibler Dateien (PreToolUse,
exit 2), **SessionStart-Kontext** (z. B. aktuellen PLAN-Schritt ausgeben). Secrets blockt man
zusätzlich über `permissions.deny` (§4) — doppelter Boden. Merksatz aus der Doku: *CLAUDE.md ist Kontext,
kein Enforcement* — was **immer** gelten muss, gehört in einen Hook oder eine Deny-Regel.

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

## 3) Subagenten-Frontmatter (`.claude/agents/*.md`) — Feldliste (verifiziert 2026-09-07)
`name`, `description` (steuert Auto-Delegation!), **`model`** (`sonnet|opus|haiku|fable|inherit` oder volle
ID — **im Scaffold nur Aliasse**, s. `capability-rubric.md` Regel 1), `effort` (`low|medium|high|xhigh|max`),
`tools` (Allowlist) / `disallowedTools`, `skills` (Skills vorladen), `mcpServers`, `maxTurns` (Runden-Limit —
Enforcement war 07/2026 lückenhaft; nicht als hartes Gate verlassen), `memory` (`user|project|local` —
agent-eigenes Gedächtnis in `.claude/agent-memory/<name>/`, erste 200 Zeilen gehen bei **jedem** Aufruf in
den System-Prompt), `background: true`, `isolation: worktree` (eigener Git-Worktree → parallele Builder
kollidieren nicht), `hooks` (agent-scoped), `color`, `permissionMode`, `initialPrompt`.
- **Nie aus dem Scaffold emittieren:** `permissionMode: bypassPermissions` und `initialPrompt` — beides
  hebelt die Kontrolle des Users aus.
- **`memory:` für Projekt-Agenten nicht als Default:** kollidiert mit dem Vault als einziger Wahrheit (`/lesson`,
  `/dream` sehen `agent-memory/` nicht) und lädt unkonditioniert 200 Zeilen je Aufruf — das Gegenteil von
  „nur die zur `area` passenden Lessons". Rollen-Scoping macht `.claude/rules/` (§4b) sauberer.
- Env-Overrides: `CLAUDE_CODE_SUBAGENT_MODEL` (Default für Subagenten ohne `model:`),
  `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` (erzwingt ein Modell für **alle** Subagenten — nützlich für Budget-Tests).
- **Nested Subagents** (bis 5 Ebenen) sind möglich; sparsam nutzen (Kontext-Hygiene). Die Auto-Memory der
  Hauptsession wird **nicht** in Subagenten geladen (Ausnahme: `context: fork`).
- Constraints **technisch** durchsetzen (Reviewer: `tools: Read, Grep, Glob, Bash` = kann nicht editieren).
- Agents-Ordner wird **rekursiv** gescannt (`.claude/agents/review/…` ok).

## 4) Settings & Permissions (`.claude/settings.json`) — weniger Prompts, mehr Sicherheit
Präzedenz: `settings.local.json` (persönlich, gitignored) > Projekt `settings.json` > `~/.claude/settings.json`.
```jsonc
"permissions": {
  "allow": [ "Bash(npm run test*)", "Bash(npm run build*)" ],   // Gate-Befehle freigeben → autonomer Lauf
  "deny":  [ "Read(.env*)", "Read(**/secrets/**)", "Edit(.env*)" ] // Secrets hart sperren
}
```
- Patterns: `Bash(exakter-befehl)`, `Bash(prefix *)`, `Read/Edit/Write(glob)`.
- **Deny-Regeln greifen in JEDEM Modus** — auch in Auto Mode und `bypassPermissions`. Seit Auto Mode Default
  ist (§9), ist die Deny-Liste die **tragende** Schutzschicht des Scaffolds, keine Deko.
- **Auto-Mode-Falle (wichtig für Scaffolds):** `"defaultMode": "auto"` (und `bypassPermissions`) wirkt **nicht**
  aus `.claude/settings.json` / `settings.local.json` — nur aus `~/.claude/settings.json` oder Managed Settings.
  Die **VS-Code-Extension liest Projekt-Settings für den Startmodus gar nicht.** → Im Projekt **kein**
  `defaultMode` setzen; der Modus ist Sache des Users (Shift+Tab / Mode-Indikator).
- `additionalDirectories` für Zugriffe außerhalb des Projektordners.
- **Built-in `/fewer-permission-prompts`**: scannt Transkripte und schlägt eine Allowlist vor —
  dem User nach den ersten 1–2 Sessions empfehlen (in Auto Mode weniger nötig, aber für `ask`-Regeln nützlich).
- Weitere Keys (v2.1.257+): `timeZone`/`timeFormat`, `bashOutputMaxChars` (bis 128K), `managedMcpServers`.
- Sandbox-Bash existiert (`sandbox.enabled`, Linux-Container/WSL2) — nur erwähnen, wenn gefragt.

## 4b) `.claude/rules/` — Regeln pro Pfad/Rolle (der native Kontext-Hygiene-Mechanismus)
Markdown-Dateien in `.claude/rules/` (rekursiv, ein Thema je Datei). **Ohne** Frontmatter laden sie wie
`CLAUDE.md` bei jedem Start. **Mit `paths:`-Frontmatter laden sie nur, wenn Claude passende Dateien liest:**
```markdown
---
paths:
  - "src/api/**/*.ts"
  - "tests/**/*.test.ts"
---
# API-Regeln
- Jeder Endpoint validiert Input …
```
Das ist genau das Prinzip „Regeln/Lessons pro Bereich skopen" (`skills-and-agents.md` §5b) — nativ, ohne
dass der Orchestrator selektieren muss. Einsatz im Scaffold: **bereichsspezifische Konventionen** (Frontend/
Backend/Engine-Ordner, Datenschutz-Zone, `_rohdaten/`) als path-scoped Rule statt als CLAUDE.md-Absatz;
CLAUDE.md bleibt unter **200 Zeilen** (Doku-Richtwert; `/doctor` schlägt Trims vor). User-weite Regeln:
`~/.claude/rules/`. Was nur bei bestimmten **Aufgaben** gebraucht wird, bleibt ein Skill.

## 5) CLAUDE.md-Mechanik
- **`@imports`**: `@pfad/zur/datei.md` in CLAUDE.md lädt Dateien beim Start (max. 4 Ebenen tief).
  Sparsam — Importe kosten immer Kontext. Gut für: kurze Konventionsdatei. Schlecht für: ganze Vaults.
- **`CLAUDE.local.md`** = persönliche Projekt-Notizen (auto-gitignored). **`~/.claude/CLAUDE.md`** = global.
- **Nested:** `unterordner/CLAUDE.md` wird on-demand geladen, wenn Claude dort arbeitet — gut für
  Monorepos/große Projekte (Bereichs-Regeln nur im Bereich). Alternative: `.claude/rules/` mit `paths:` (§4b).
- **AGENTS.md:** Claude Code liest `CLAUDE.md`, **nicht** `AGENTS.md`. Nutzt ein Repo AGENTS.md für andere
  Agenten (Codex, Cursor …): `@AGENTS.md` als erste Zeile der CLAUDE.md importieren (auf **Windows** der Weg —
  Symlink braucht Admin/Developer-Mode). `/import` übernimmt fremde Agent-Configs einmalig.
- **HTML-Kommentare** (`<!-- … -->`) in CLAUDE.md werden vor dem Laden entfernt → Maintainer-Notizen kosten
  keine Tokens (nützlich für Template-Hinweise).
- `/memory` zeigt/verwaltet alles Geladene; `/context` zeigt, was wirklich geladen wurde; `/init` generiert
  eine CLAUDE.md aus dem Codebestand.
- **Auto-Memory der Hauptsession:** Claude schreibt selbst Notizen nach `~/.claude/projects/<projekt>/memory/`
  (machine-local, nicht im Repo; erste 200 Zeilen von `MEMORY.md` je Session). Ergänzt den Vault, ersetzt ihn
  nicht — der Vault ist die versionierte, menschenlesbare Wahrheit; Auto-Memory ist Claudes privater Zettel.

## 6) Sessions, Checkpoints, Kontext
- **Checkpoints:** `Esc Esc` bzw. `/rewind` → zu früherem Zustand zurück (Code + Konversation).
  Ergänzt Git, ersetzt es nicht.
- `claude --continue` / `--resume` nimmt Sessions wieder auf; `claude agents` zeigt alle Sessions auf einen Blick.
- `/clear` (Reset) vs. `/compact <Fokus>` (verdichten); `/context` zeigt Kontext-Verbrauch; `/cd <dir>` wechselt
  das Arbeitsverzeichnis mitten in der Session (Cache bleibt).
- **Git ist das eigentliche Sicherheitsnetz:** Repo beim Scaffold initialisieren, **Commit nach jedem
  bestandenen Gate** = billiges Rollback + sauberes Diff für Reviews.
- **Auto-Mode-Classifier und Git:** In Auto Mode blockt der Classifier standardmäßig Force-Push,
  `git reset --hard`, `git checkout -- .`, `git restore .`, `git clean -fd`, `git stash drop/clear` und
  `git commit --amend` auf fremde/gepushte Commits. Scaffold-Anleitungen dürfen diese Befehle nicht als
  Routine vorsehen — Rollback läuft über Checkpoints, Branches oder einen neuen Commit.

## 7) Headless & CI — Gates ohne Menschen
- `claude -p "prompt"` = nicht-interaktiv. Flags: `--output-format json|stream-json`,
  `--allowedTools`, `--permission-mode`, `--max-turns`, `--append-system-prompt`,
  **`--permission-prompts none`** (v2.1.259+ — im Bundle 2.1.258 noch nicht: alles, was prompten würde, wird
  automatisch verweigert — der richtige Baustein für unbeaufsichtigte Gate-Läufe statt
  `--dangerously-skip-permissions`).
- Headless-Sessions starten in **Manual** (nicht Auto) — Allowlist für die Gate-Befehle also weiterhin nötig.
- Damit lassen sich **Gate-Läufe in CI** fahren (z. B. nightly `verify` + Report) und das
  „3-Oberflächen"-Prinzip aus V6 erfüllen: human / agent-first / **headless**.
- GitHub: `@claude`-Mentions via Claude-GitHub-App/Action für PR-Reviews.

## 8) Parallelität
- **`claude --worktree`**: Session in eigenem Git-Worktree (isolierte Edits, Auto-Cleanup).
- Subagent-Frontmatter `isolation: worktree` für parallele Builder ohne Dateikonflikte.
- `Ctrl+B`: laufenden Task in den Hintergrund; Dev-Server etc. als Background-Task starten; `/tasks` listet.
- **Cross-Session-Messaging** (auch natives Windows ab v2.1.234): Sessions können sich Befunde/Entscheidungen
  schicken. Split-Pane-Ansicht nur tmux/iTerm2 (nicht VS-Code-Terminal/Windows Terminal).

## 9) Denkleistung & Modi (verifiziert 2026-09-07)
- **`ultrathink`** als Wort im Prompt → maximales Nachdenken für DIESEN einen Schritt.
- `/effort low–max` — **Default `high`** auf allen Modellen (Ausnahme Opus 4.7: `xhigh`); Review `max`;
  Coding/Agentic auf Opus 5/Sonnet 5 darf `xhigh`. `/effort s <stufe>` = nur für diese Session.
- **`ultracode`** = Claude-Code-Setting (`/effort ultracode`, `--effort ultracode`, `"ultracode": true`):
  `xhigh` + Dynamic Workflows (§9b). Kein Effort-Level im API-Sinn.
- **`/model opusplan`**: Opus **plant** (Plan-Mode), Sonnet **führt aus**. `fable`/`best` → Fable 5.1 (Budget:
  `capability-rubric.md`). Defaults je Plan: Max/Enterprise → Opus 5, Pro → Sonnet 5.
- `/fast on|off` (Fast Mode, Opus 5/4.8): ~2× Kosten für ~2,5× Output-Speed — Research Preview, **nur Claude
  API**, im Abo nicht relevant.
- `/goal <ziel>`: persistentes Ziel, Claude arbeitet bis erfüllt (`/goal clear` beendet).
- **Auto Mode ist seit v2.1.228 (Windows: v2.1.233) der Start-Default auf Pro/Max/Team** (Enterprise, `-p`
  und API-Keys: Manual). Ein Classifier-Modell prüft jede Aktion (zählt nicht gegen das Usage-Limit); blockt
  Eskalation über den Auftrag hinaus, destruktive Git-Befehle (§6), Secrets-Exfiltration, Sicherheits-Tests
  aushebeln u. a. Nach 3 Blocks in Folge / 20 gesamt fällt die Session auf Prompting zurück. **Aussagen des
  Users im Chat („nicht pushen") wirken als Block-Signal.** Konsequenz für Scaffolds: `permissions.deny` härten
  (§4), keine `defaultMode`-Zeile im Projekt, `ask`-Regeln für echte Freigabe-Punkte.

## 9b) Multi-Agent-Orchestrierung im Harness (verifiziert 2026-09-07)
- **Dynamic Workflows** (alle bezahlten Pläne; Pro: in `/config` einschalten): User sagt „use a workflow" oder
  nutzt **`ultracode`** → Claude schreibt ein **Orchestrierungs-Skript** (deterministischer Code + Subagenten:
  Fan-out, Verify-Panels, Pipelines) und führt es aus; `/workflows` zeigt Runs, `s` speichert einen Run als
  Command nach `.claude/workflows/`. **Explizites Opt-in nötig** (Token-Kosten zählen voll gegen das Plan-
  Limit); Größen-Richtwert Default `medium` = **<15 Agenten** (`/config workflowSizeGuideline=…`), Warnung ab
  25 Agenten, max. 16 gleichzeitig. Das Claude-Code-Team nutzt das Muster für Code-Review (Fan-out Befunde →
  je Befund adversariale Prüfung → Filter) — im Scaffold als **Ausnahme-Option** für große Audits/Migrationen
  nennen, nicht als Default-Gate (`evals.md` §6 Stufe 3).
- **Agent Teams** (weiter experimentell, `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`): benannte Teammates mit
  geteilter Task-Liste + Messaging. Nicht in Scaffolds verdrahten.
- **Background-Sessions:** `background: true` im Agent-Frontmatter; `/resume` und `claude agents` listen sie.
  Für lange Gate-/Verify-Läufe neben interaktiver Arbeit. `Monitor`-Tool: Claude beobachtet einen Prozess/
  Stream und reagiert auf Ereignisse.

## 9c) Artifacts — Spec, Mockup, Report als geteilte Web-Seite
`Artifact`-Tool (Pro/Max/Team/Enterprise, CLI v2.1.183+): Claude veröffentlicht eine HTML-Seite auf claude.ai
(privat per Default, Redeploy auf dieselbe URL, `/artifacts` listet). Gut für: **Design-Richtungen, Spec-
Reviews, Verifikations-Reports, PR-Walkthroughs** — der User liest im Browser statt Markdown im Terminal, mit
Diagrammen/Mockups (Claude-Code-Team: Artifacts ersetzen dort zunehmend `AskUserQuestion`). **Plan-Gate:
Kommentar-Threads mit Claude-Antworten nur auf Team/Enterprise und nur bei org-intern geteilten Artifacts** — auf
Pro/Max ist ein Artifact eine **Präsentationsfläche**, kein Rückkanal (Feedback kommt weiter im Chat). Optionale
Capabilities (db/assets/user) nur bei echtem Bedarf; lokale HTML-Datei bleibt für das 1:1-Intake der Default,
Artifact als Angebot, wenn der User einen Link will. `/design` (Research Preview) = Artboard-Canvas für UI-Mockups.

## 9d) Eine Ebene über der Session: `/loop` vs. `/schedule` (Routines)
„Prompting one level above the session" (Claude-Code-Team): wiederkehrende Arbeit nicht jedes Mal anstoßen.
- **`/loop [intervall] [command]`** — **lokal**, in dieser Session, optional selbst getaktet (Claude wählt
  die Pause). Für: Deploy/CI beobachten, wiederkehrende Gate-Läufe während der Arbeit.
- **`/schedule` / Routines** (claude.ai/code/routines; Research Preview, alle bezahlten Pläne) — **Cloud**,
  Cron (min. **1 h**), Trigger auch per API/GitHub-Webhook; Output = PR/Commit/Webhook. **Kein Zugriff auf
  lokale Dateien** (frischer Clone eines Git-Remotes), keine Permission-Prompts; Tageslimit pro Account
  (Stand in der Web-Oberfläche). Für: nightly Verify + Report, Feedback bucketen, Abhängigkeits-Checks.
- Im Scaffold: als **Option** in die Projekt-CLAUDE.md, nicht verdrahten — braucht Remote-Repo + Plan-Check.

## 10) MCP — zuletzt in der Hierarchie, aber richtig
Projekt-Config in **`.mcp.json`** (ins Git) oder via `claude mcp add`:
```json
{ "mcpServers": { "playwright": { "type": "stdio", "command": "npx",
  "args": ["-y", "@playwright/mcp@latest"] } } }
```
- **Playwright MCP** ist der eine MCP, der sich bei UI-Projekten fast immer lohnt
  (Claude klickt/screenshottet die eigene App → agent-native Verifikation, V6).
- Sonst gilt die Tool-Hierarchie: Primitives → Custom → MCP → Code-statt-MCP.

## 11) Built-ins nutzen statt selbst bauen (Skill-Finder-Stufe 0) — verifiziert 2026-09-07
Vor JEDEM Eigenbau prüfen — das liefert Claude Code schon mit:
| Built-in | Zweck |
|---|---|
| `/code-review [low–max]` | Review des Diffs/Branches (Bugs, Vereinfachung); `--fix` wendet an, `--comment` postet in PR |
| `/code-review ultra` (Alias `/ultrareview`) | Cloud-Multi-Agent-Review des Branches/PRs (bis ~45 Min, kostenpflichtig) — für kritische Gates |
| `/security-review` | Security-Review der anstehenden Änderungen |
| `/simplify` | Reuse-/Vereinfachungs-Pass über geänderten Code |
| `/run` | App wirklich starten & Verhalten prüfen (nicht nur Tests) |
| `/deep-research` | Multi-Quellen-Recherche mit Verifikation (mitgeliefertes Workflow-Beispiel) |
| `/design` | Design-Canvas/Artboards für UI-Mockups (Research Preview) |
| `/fewer-permission-prompts` | Allowlist aus echten Sessions generieren |
| `/loop` · `/schedule` | wiederkehrende Läufe lokal / geplante Cloud-Routines (§9d) |
| `/skill-doctor` · `/usage` | Skill-/Plugin-Nutzung + Kontextkosten · Token-Treiber je Skill/Subagent/MCP |
| `/init` · `/doctor` · `/config key=value` | CLAUDE.md generieren · Setup + CLAUDE.md-Trim prüfen · Setting setzen |

Eigener Reviewer-Agent bleibt sinnvoll (projektspezifisches Gate); für allgemeine Reviews
zusätzlich `/code-review` empfehlen.

## 12) Plugins & Slack (nur Hinweis)
- **Plugins** bündeln Commands/Agents/Skills/Hooks/MCP als installierbares Paket (`/plugin`, Marketplaces);
  `claude plugin eval` (Early Access) misst Skills mit Static-Check + LLM-Judge + Monte-Carlo. Relevant, wenn ein
  bewährtes Projekt-Setup **teilbar** gemacht werden soll — der natürliche End-Ausbau dieses Prompt Masters.
- **Claude in Slack:** „Claude Code in Slack" (Pro/Max/Team/Enterprise: Workspace-Admin installiert die App,
  User verbindet Konto) vs. **Claude Tag** (Slack-nativer Teammate mit Kanal-Kontext, Beta, **nur Team/
  Enterprise**). Das Claude-Code-Team arbeitet inzwischen überwiegend über Claude Tag auf Ziel-Ebene — für
  Abo-Einzelnutzer Ausblick, nicht Scaffold-Bestandteil.
