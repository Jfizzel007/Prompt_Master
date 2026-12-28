# Prompt Master

**Ein Meta-Werkzeug für Claude Code: Aus einer Projektidee entsteht per Interview ein vollständig
eingerichtetes, eigenständig weiterarbeitendes Projekt — mit Spec, Plan, Verifikations-Gates,
Modell-Routing, Agenten und einem Obsidian-Gedächtnis. Und das Werkzeug lernt aus jedem eigenen Lauf.**

> *English summary:* Prompt Master is a methodology-as-code scaffolder for Claude Code. It interviews
> the user, writes a spec, and generates a self-contained project (instructions, plan with
> verification gates, model routing, agent roster, Obsidian knowledge vault, git). It applies its own
> methodology to itself: every run is smoke-tested and retrospected into a meta-vault, and recurring
> lessons are promoted into the methodology files. Everything is plain Markdown and JSON — no runtime,
> no dependencies.

![Claude Code](https://img.shields.io/badge/Claude_Code-2.1.26x-blue) ![Markdown only](https://img.shields.io/badge/runtime-none%20%7C%20Markdown%20%2B%20JSON-lightgrey) ![License](https://img.shields.io/badge/license-MIT-green) ![Status](https://img.shields.io/badge/status-in%20use%2C%20evolving-orange)

---

## Inhalt
1. [Das Problem](#1-das-problem)
2. [Die Lösung in einem Bild](#2-die-lösung-in-einem-bild)
3. [Was ein erzeugtes Projekt bekommt](#3-was-ein-erzeugtes-projekt-bekommt)
4. [Design-Prinzipien](#4-design-prinzipien)
5. [Selbstverbesserung: das Werkzeug lernt](#5-selbstverbesserung-das-werkzeug-lernt)
6. [Aufbau dieses Repositories](#6-aufbau-dieses-repositories)
7. [Benutzung](#7-benutzung)
8. [Arbeitsweise und KI-Einsatz](#8-arbeitsweise-und-ki-einsatz)
9. [Stand, Grenzen, Roadmap](#9-stand-grenzen-roadmap)
10. [Lizenz](#10-lizenz)

---

## 1. Das Problem

Projekte mit KI-Coding-Agenten starten meist ohne Spec, ohne Plan, ohne Verifikation und ohne
Gedächtnis. Nach wenigen Sessions weiß niemand mehr, *warum* etwas so gebaut wurde; der Agent
wiederholt alte Fehler; der Kontext quillt über; „mach es besser" führt ins Leere.

Die Gegenmittel sind bekannt und von Anthropics Applied-AI-Team öffentlich beschrieben: Interview
statt Raten, Evals statt Bauchgefühl, Progressive Disclosure statt Mega-Prompts, sparsame Subagenten,
Verifikation ins Artefakt, ein wachsendes Gedächtnis. Sie werden nur selten **konsequent von Tag 1**
umgesetzt, weil das Disziplin und Detailwissen über viele kleine Harness-Features verlangt.

**Prompt Master gießt diese Praxis in ein reproduzierbares Setup.** Einmal interviewen, einmal
scaffolden, und das Zielprojekt ist so aufgesetzt, wie man es von Hand nur mit viel Erfahrung schafft.

## 2. Die Lösung in einem Bild

```mermaid
flowchart LR
    A["Idee des Users"] --> B["Phase 0 · Intake<br/>Interview → bestätigte Spec"]
    B --> C["Phase 1 · Scaffold<br/>Zielordner, Struktur, Git"]
    C --> D["Phase 2 · Orchestration<br/>Modell-Routing, Gates, Agenten"]
    D --> E["Phase 3 · Memory<br/>Obsidian-Vault, Lessons"]
    E --> F{"Smoke-Test<br/>frischer read-only Agent"}
    F -- FAIL --> C
    F -- PASS --> G["Übergabe:<br/>eigenständiges Projekt"]
    G --> H["/retro → Meta-Vault"]
    H -. "Muster ≥ 2× bewährt" .-> I["fest in Methodik einbauen"]
    I -.-> B
```

Der Prompt Master baut das Projekt **nicht im eigenen Ordner**. Er schreibt in einen vom User
bestätigten Zielordner und übergibt. Danach genügt im Zielordner ein „mach weiter" oder `/next`:
Die erzeugte `CLAUDE.md` enthält alles, was die nächste Session wissen muss.

## 3. Was ein erzeugtes Projekt bekommt

```
<projekt>/
  CLAUDE.md            Projekt-Gehirn: Weitermachen-Anleitung, Gate, Routing, Sicherheit, Arbeitsweise
  spec.md              die im Interview bestätigte Spezifikation
  PLAN.md              MVP in kleine Schritte, jeder mit prüfbarem Erfolgskriterium (Gate)
  vault/               Obsidian-Vault: decisions/ lessons/ sources/ index.md log.md
  .claude/
    settings.json      Permission-Allowlist für autonome Gates, Deny-Liste als harte Schutzschicht
    commands/          /next  /gate  /lesson  /dream  /handover
    agents/            builder (Sonnet) · reviewer (Opus, read-only) · researcher
    rules/             optional: pfadgebundene Regeln, laden nur beim Arbeiten an passenden Dateien
  .gitignore + Git     Commit nach jedem bestandenen Gate
```

| Baustein | Zweck |
|---|---|
| **Gate je Plan-Schritt** | Nichts gilt als fertig, bevor ein deterministischer Check grün ist; Probes abseits des Happy Path sind Pflicht. |
| **Modell-Routing** | Opus orchestriert und verifiziert, Sonnet-Subagenten erledigen größere Routine, Eskalation auf Opus bei Gate-Fail. Nur Aliasse, keine festen Modell-IDs. |
| **Reviewer, coverage-first** | Frischer, read-only Blick; meldet alle Befunde mit Schwere und Konfidenz, das Verdict zählt nur Gate-Befunde. |
| **Rückgabe-Vertrag** | Jeder Subagent liefert Geändert · Verifiziert (Befehl + Ergebnis wörtlich) · Annahmen · Offenes. |
| **Vault mit `area`-Scoping** | Lessons und Entscheidungen als eine Datei je Erkenntnis; Sessions laden nur die zum Task passenden. |
| **`/dream`** | Vault-Pflege: dedupen, Staleness gegen den Code prüfen, Index neu bauen, Skill-Kandidaten nennen. |

## 4. Design-Prinzipien

- **Progressive Disclosure.** Die `CLAUDE.md` bleibt kurz, weil sie immer geladen wird. Methodik
  liegt in `references/` und wird erst bei Phasenbeginn gelesen. Dasselbe Prinzip bekommen die
  erzeugten Projekte (Rules mit Pfad-Scoping, Lessons mit `area`).
- **Verifikation vor Behauptung.** Gates sind Mini-Evals. Reviews liefern erst Befunde, dann das
  Urteil, weil ein autoregressives Modell eine zuerst genannte Note nur noch rationalisiert.
- **Kontext-Hygiene.** Ein Subagent bekommt seinen Auftrag, den Zweck und die für seine Rolle
  relevanten Regeln, nie den ganzen Vault. Überfüllter, widersprüchlicher Kontext sieht aus wie ein
  Modellfehler und ist keiner.
- **Leitplanken aus Code, nicht aus Prosa.** Was immer gelten muss, steht in `permissions.deny`, in
  Hooks oder in einem Validator, nicht in Großbuchstaben im Prompt.
- **Zeitgebundene Fakten sind gestempelt.** Modelle, Preise und Harness-Features tragen ein
  Verifikationsdatum. Ein dokumentierter Selbst-Update-Lauf erneuert sie, mit einem unabhängigen
  Judge-Agenten als zweiter Meinung.
- **Simplicity First, Surgical Changes.** Karpathys Regeln gelten für das Werkzeug und für alles,
  was es erzeugt.

## 5. Selbstverbesserung: das Werkzeug lernt

Das Alleinstellungsmerkmal: Prompt Master wendet seine Methodik auf sich selbst an.

```mermaid
flowchart TD
    R["Lauf beendet"] --> S["Smoke-Test: frischer Agent prüft den Output"]
    S --> T["/retro: Reibung, User-Feedback, Smoke-Befunde"]
    T --> L["meta/lessons/ · eine Erkenntnis je Datei, mit area"]
    L --> X["meta/index.md + meta/log.md"]
    X --> P{"Muster ≥ 2× aufgetreten?"}
    P -- ja --> M["fest in references/ oder templates/ einbauen<br/>Lesson im Index als eingebaut markieren"]
    P -- nein --> N["Lesson bleibt Merkzettel"]
```

Der Meta-Vault (`meta/`) ist die versionierte Geschichte des Werkzeugs: 32 Lessons, 14 Log-Einträge
(Projektläufe und Selbst-Updates), ein Index, in dem jede Lesson entweder offen oder mit Datum als
„eingebaut" markiert ist. Beispiele für Promotionen, die daraus entstanden sind:

| Wiederkehrendes Muster | Was daraus wurde |
|---|---|
| Vom Scaffold bereits verifizierte Plan-Schritte standen als offen | „Meilenstein 0" im PLAN-Template |
| Projekte um bestehenden Code statt Greenfield | eigener Modus mit Bestandsschutz per Deny-Liste und Reproduktions-Gate |
| Sensible Privatdaten, kein Git gewünscht | konsistenter „lokal-only"-Modus über Settings, Commands und Plan |
| Ein fremdes lokales Modell soll das Harness fahren | Modus mit Brücke, Prüfstand und Leitplanken aus Code |
| Modell- und Preisfakten veralteten in Wochen | Stempelpflicht + Selbst-Update-Lauf mit Judge-Prüfung |
| Prompts für ältere Modelle waren zu vorschreibend | Prompting-Referenz für die Claude-5-Familie, Templates auditiert |

## 6. Aufbau dieses Repositories

```
Prompt_Master/
  CLAUDE.md                     Einstieg: wird beim Öffnen des Ordners geladen, macht Claude zum Prompt Master
  AGENTS.md                     abgeleitete Kopie der CLAUDE.md für Agenten, die AGENTS.md lesen (z. B. Codex)
  references/                   Methodik, gelesen bei Bedarf (Progressive Disclosure)
    phase-0-intake.md           Interview-Technik
    phase-1-scaffold.md         Zielordner, Struktur, Git, drei Modi (Greenfield, Bestandscode, Fremdmodell)
    phase-2-orchestration.md    Routing, Gates, Triage, Rückgabe-Vertrag
    phase-3-memory.md           Vault, Lessons, /dream
    capability-rubric.md        Task-Typ → Modell und Effort (gestempelt)
    power-features.md           verifizierte Harness-Mechanik: Hooks, Permissions, Rules, Workflows, Artifacts
    prompting-claude-5.md       wie erzeugte Prompts formuliert sein müssen
    evals.md                    Gates als Evals, Judge-Regeln, QA-Loop
    skills-and-agents.md        Tool-Hierarchie, Skill-Finder, Agent-Roster
    tool-skill-authoring.md     Skills und Tools gut bauen (A baut, B testet)
    self-improvement.md         Meta-Loop: Smoke-Test, /retro, Selbst-Update-Lauf, Promotion
  templates/                    Vorlagen für den Zielordner (Platzhalter {{...}})
    project-CLAUDE.md.template · PLAN.md.template · spec.md.template · settings.json.template
    commands/  agents/  vault/
  meta/                         Meta-Vault: Lessons, Log, Index des Werkzeugs über sich selbst
  knowledge/                    destillierte Wissensbasis (Anthropic-Talks, Karpathy-Regeln)
  .claude/commands/retro.md     Selbst-Retro-Command
```

Keine Laufzeitumgebung, keine Abhängigkeiten: Das Repository besteht aus Markdown und JSON und wird
vollständig vom Claude-Code-Harness interpretiert.

## 7. Benutzung

1. Ordner in VS Code öffnen und eine Claude-Code-Session starten. Empfohlen: `/model opus` oder
   `/model fable`, Auto Mode, `/effort high`.
2. Claude lädt die `CLAUDE.md` und stellt sich als Prompt Master vor.
3. Projekt in eigenen Worten beschreiben. Es folgt ein Interview bis zur bestätigten Spec.
4. Zielordner nennen und bestätigen. Der Prompt Master legt dort alles an, testet den Output mit
   einem frischen Agenten und übergibt.
5. Zielordner in einer neuen Session öffnen, `vault/` in Obsidian öffnen, `/next` sagen.
6. Am Ende eines Laufs im Prompt-Master-Ordner `/retro` ausführen, damit das Werkzeug lernt.

Commands im erzeugten Projekt: `/next` (nächster Schritt mit Gate) · `/gate` (Verifikation) ·
`/lesson` (Erkenntnis in den Vault) · `/dream` (Vault-Pflege) · `/handover` (Sitzungsabschluss).

## 8. Arbeitsweise und KI-Einsatz

Dieses Repository ist mit Claude Code entwickelt worden, und zwar bewusst so, dass die Arbeit
nachvollziehbar bleibt:

- **Methodik vor Code.** Jede Regel im Werkzeug hat eine Begründung und eine Quelle (Anthropic-Talks,
  offizielle Doku, eigene Läufe). Regeln ohne Prüfmechanismus werden gestrichen.
- **Jede Änderung ist geprüft.** Größere Updates durchlaufen einen unabhängigen Judge-Agenten
  (Faktencheck mit Belegen) und einen frischen Smoke-Test-Agenten (Konsistenz), bevor sie committet
  werden. Die Befunde stehen in `meta/log.md`.
- **Entscheidungen sind dokumentiert.** Was warum eingebaut, verworfen oder zurückgestellt wurde,
  steht im Meta-Vault; die Commit-Historie folgt einem Präfix-Schema (`meta:`).
- **Ehrlich zu Grenzen.** Zeitgebundene Aussagen tragen ein Datum; Plan-gebundene Features (Team-
  oder Enterprise-only) sind als Ausblick markiert, nicht als Bestandteil.

## 9. Stand, Grenzen, Roadmap

**Stand (September 2026):** in aktiver Nutzung für eigene Projekte; 14 dokumentierte Einträge im Log;
Methodik auf Claude Code 2.1.26x und die Claude-5-Modellfamilie aktualisiert.

**Grenzen:** Das Werkzeug ist auf Claude Code zugeschnitten. Andere Agenten-CLIs lesen zwar
`AGENTS.md`, können aber Claude-spezifische Mechanik (Skills, Subagenten, Hooks) nur sinngemäß
nutzen. Es gibt keine automatisierten Tests des Werkzeugs selbst; die Qualitätssicherung läuft über
Smoke-Test- und Judge-Agenten je Lauf.

**Roadmap:**
- Paketierung als Claude-Code-Plugin (Commands, Agents, Hooks teilbar)
- headless CI-Gates für erzeugte Projekte (`claude -p`, nightly)
- optionale Anbindung eines Wissensgraphen an den Vault (llm_wiki)

## 10. Lizenz

MIT, siehe [LICENSE](LICENSE).
