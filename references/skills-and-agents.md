# Querschnitt — Tools, Skills & Agents: finden, nutzen, selbst bauen

Erfüllt das Ziel „Skills besser abrufen/finden und nur bei Bedarf selbst bauen" + sauberes
Agent-Management. Gilt für das **erzeugte Projekt** und als Disziplin generell. Leitsatz:
**wenige, scharfe Einheiten > große Bibliothek** (sonst leidet die Auffindbarkeit).

## 1) Tool-Hierarchie (immer von oben wählen)
1. **Claude-Code-Primitives**: bash/Dateisystem, **Code-Ausführung**, Websuche, To-Do-Liste. **Erst diese.**
2. **Custom Local Tools** — nur, wenn ein Primitive nicht reicht; nur für dieses Projekt.
3. **MCP** — nur, wenn mehrere Clients/Agenten denselben **standardisierten, governten** Tool-Satz
   brauchen. ⚠️ Nicht zu MCP rennen — überlappende MCP-Server verschmutzen den Kontext.
4. **Code statt MCP** — CLIs/APIs per Code aufrufen lassen, wenn das flexibler ist.
- **Faustregel:** Code-Ausführung **>** Daten in den Kontext laden (Script schreiben, Ergebnis lesen → spart Tokens).

## 2) Skill-Finder (VOR dem Bauen)
Bevor ein neuer Skill/Agent entsteht, der Reihe nach prüfen:
1. Reicht ein **Claude-Code-Primitive**? → nichts bauen.
2. Gibt es ein **Built-in**? `/code-review`, `/security-review`, `/simplify`, `/run`, `/deep-research`,
   `/design`, `/fewer-permission-prompts`, `/loop`, `/schedule`, `/skill-doctor`, `/init` … (Liste:
   `references/power-features.md` §11) → nichts bauen, in der Projekt-CLAUDE.md referenzieren.
3. Gibt es schon einen **passenden Skill**? Suchen in:
   - global: `~/.claude/skills/`
   - projekt: `<projekt>/.claude/skills/`
4. Nur wenn nichts passt **und** der Bedarf **wiederkehrt** → bauen (Skill-Smith, siehe unten).

## 3) Skill vs. Command vs. Agent vs. inline — Entscheidung
- **inline** (kein Artefakt): einmalige Aufgabe → einfach erledigen.
- **Skill**: wiederkehrendes **Wissen/Workflow**, das **Claude bei Bedarf selbst** in den Kontext
  zieht (progressive disclosure). Z. B. Testprozess, Brand/UI-Komponenten, Domänen-Policy.
- **Command** (`.claude/commands/*.md`): wiederkehrender Workflow, den der **User anstößt**
  (`/next`, `/gate`, `/dream` …). Frontmatter + `$ARGUMENTS` + `` !`befehl` ``-Preprocessing —
  Syntax: `references/power-features.md` §2.
- **Subagent**: separater Lauf mit **eigenem Kontext**. Schwelle: wenige Tool-Calls → selbst;
  größeres, unabhängiges Stück → Builder; frischer Blick auf nicht-triviale Änderungen → Reviewer;
  Parallelisierung nur bei wirklich getrennten Strängen (`references/prompting-claude-5.md` §5 —
  Opus 5 delegiert von sich aus zu viel).
- **Hook** (`.claude/settings.json`): Automation, die **immer und deterministisch** greifen muss
  (Format nach Edit, Secrets-Schutz, SessionStart-Kontext) — nicht vom Modell abhängig.
  Syntax: `references/power-features.md` §1.

## 4) Skill-Smith (selbst bauen — nur bei echtem, wiederkehrendem Bedarf)
> **Vollständige Bau-Anleitung** (offizielle Anthropic-Best-Practices, mit Verbatim-Regeln):
> `references/tool-skill-authoring.md`. Dort: Claude-A-baut/Claude-B-testet-Workflow, Eval-zuerst,
> `description`-Trigger-Craft, Progressive Disclosure, Freiheitsgrade, Custom-Tool-Design. **Kernsatz:
> Claude kennt das Skill-Format nativ — „bau mir einen Skill für X" genügt; die Referenz macht das
> Ergebnis gut statt nur vorhanden.** Hier nur die Kurz-Struktur:

Struktur (schlank halten):
```
.claude/skills/<name>/
  SKILL.md      # Frontmatter: name + description  ← DESCRIPTION = TRIGGER (präzise Wörter, DE+EN!)
                # Body: kurz — wann nutzen, knapper Ablauf, Verweise auf references/
  references/   # Details, die ERST bei Bedarf gelesen werden (progressive disclosure)
  templates/    # optionale Vorlagen
```
- Die **`description`** entscheidet, ob/wann der Skill automatisch gezogen wird → präzise, eindeutige
  Trigger-Formulierung.
- **SKILL.md kurz**; alles Tiefe in `references/`.
- **Quelle neuer Skills:** bewährte Muster aus `vault/lessons/` — etwas, das **mehrfach** erfolgreich
  war, zu einem Skill destillieren (selbstverbessernd, ohne Wildwuchs).
- Nach dem Bauen: an einem echten Fall **testen** (Trigger greift? Output korrekt?).

## 5) Agent-Management
- **Definition:** `<projekt>/.claude/agents/<name>.md`. Frontmatter: `name`, `description`, `model`,
  **`effort`** (`low/medium/high/xhigh/max` — überschreibt Session-Effort), **`tools:`** (Allowlist)
  bzw. **`disallowedTools:`** (Capabilities einschränken). Body = rollen-spezifische Regeln + Auftrag
  + Erfolgskriterium. Beispiel-Vorlagen: `templates/agents/`.
  Weitere Felder bei Bedarf (`maxTurns`, `skills`, `memory`, `background`, **`isolation: worktree`**
  für parallele Schreib-Agenten): `references/power-features.md` §3.
- **Roster schlank:** `builder` (Sonnet, high), `reviewer` (Opus, **max**, read-only), `researcher`
  (Sonnet/Haiku, high, read-only) — alle drei als Vorlage in `templates/agents/`. Projektabhängig
  weitere. Wenige, scharf umrissen.
- **Rückgabe-Vertrag in jeden Agenten:** Geändert · Verifiziert (wörtlich) · Annahmen · Offenes —
  schützt gegen die häufigste Fehlerquelle (Orchestrator↔Subagent-Bruch, V2/F2).
- **Modell & Effort pro Agent** gemäß `references/capability-rubric.md`: Default `high`,
  Review/höchste Denkleistung → **`max`**, Coding-lastige Builder dürfen **`xhigh`** (Stand siehe
  Rubrik). Eskalation auf Opus bei Gate-Fail.
- **Constraints technisch durchsetzen:** z. B. Reviewer `tools: Read, Grep, Glob, Bash` → kann nicht
  editieren (echter „frischer Blick"). So wird Hygiene erzwungen, nicht nur erbeten.
- Da stärkere Modelle mehr selbst können: im Zweifel **Subagents streichen** und Fähigkeit in den
  Haupt-Agenten ziehen.

## 5b) Kontext-Hygiene — Regeln & Lessons pro Rolle (WICHTIG)
Häufiger Fehler: **jeder Agent liest alle Regeln/Lessons** → Kontext-Verschmutzung, widersprüchliche
Vorgaben, mehr Fehler. So wird es vermieden:
- **Regel-Zuordnung:**
  - **projektweite** Regeln (Konventionen, Gate, Routing) → Projekt-`CLAUDE.md` (bewusst für alle, <200 Zeilen).
  - **rollen-spezifische** Regeln → **nur** in die jeweilige `.claude/agents/<name>.md` (builder ≠ reviewer).
  - **bereichs-/pfadspezifische** Regeln → **`.claude/rules/<thema>.md` mit `paths:`-Frontmatter** — der
    Harness lädt sie nur, wenn Claude passende Dateien liest (nativ, ohne Selektion durch den Orchestrator;
    Syntax: `references/power-features.md` §4b).
  - Lessons → `vault/lessons/` mit `area:`/`tags:` (Bereich/Rolle).
- **Selektive Weitergabe:** Der Orchestrator übergibt einem Subagenten **nur**: (a) seinen Auftrag,
  (b) die für **seine Rolle/seinen Task** relevanten Regeln + Lessons + Dateien. **Niemals** den ganzen
  Vault, alle Lessons oder die komplette Historie.
- **Agent-Datei sagt es selbst:** Jede `agents/<name>.md` soll vermerken: „Nutze nur deine eigenen
  Regeln + die zur `area` deines Tasks passenden Lessons — nicht den ganzen `vault/lessons/`-Ordner."
- Pro Task zuerst klären: „**Welche `area` ist betroffen?**" → nur diese laden.

## 6) Verifikation agent-nativ machen (wo sinnvoll)
Damit der Orchestrator selbst prüfen kann (Eskalations-Trigger):
- Artefakte so bauen, dass sie **maschinell prüfbar** sind (z. B. Tests, ein `verify`-Befehl; bei
  UI/Frontend: State maschinenlesbar im DOM via `data-verify`-Attributen statt nur visuell).
- Pro prüfbarem Baustein an **Schemas · Fixtures · Invarianten · Probes** denken (Probes = bewusst
  vom Happy Path wegdrücken) — Methodik komplett in `references/evals.md`.
- Bei Frontend optional **Playwright MCP** (Config: `references/power-features.md` §10) /
  Screenshots für Selbst-Checks; Verifikations-Beweise (Screenshots/Clips) in `verify/artifacts/`.
- Jeder PLAN-Schritt hat ein **Gate** (= Mini-Eval) → „Hill-Climbing": messen → ändern → neu messen.
- **3 Oberflächen** anstreben: human (anschauen) · agent-first (Claude prüft selbst) · headless
  (CI via `claude -p`, `references/power-features.md` §7).
