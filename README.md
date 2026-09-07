# 🛠️ Prompt Master — der Projekt-Aufsetzer für Claude Code

> **Aus einer Idee wird ein fertig eingerichtetes, eigenständiges Claude-Code-Projekt.**
> Der Prompt Master interviewt dich, schreibt eine Spec, legt im Zielordner alles an
> (CLAUDE.md, Plan, Ordnerstruktur, Obsidian-Vault, Agents, Modell-Routing, Git) — und übergibt
> ein Projekt, das **ab Sekunde 1 selbstständig weiterläuft**.

Der Prompt Master ist ein **Meta-Werkzeug**: Er baut nicht *dein* Projekt im eigenen Ordner, sondern
**richtet ein anderes Projekt optimal ein**. Danach öffnest du den Zielordner in einer neuen Session
und sagst einfach „mach weiter" — der Rest ist eingebaut.

---

## 📑 Inhalt
- [Das Problem, das er löst](#-das-problem-das-er-löst)
- [Warum der Prompt Master so gut ist](#-warum-der-prompt-master-so-gut-ist)
- [Was er konkret kann](#-was-er-konkret-kann)
- [So benutzt du ihn (Schritt für Schritt)](#-so-benutzt-du-ihn)
- [Die 4 Phasen im Detail](#-die-4-phasen-im-detail)
- [Was im Zielordner entsteht](#-was-im-zielordner-entsteht)
- [Der Selbstverbesserungs-Loop](#-der-selbstverbesserungs-loop-das-besondere)
- [Projekt-Commands](#-die-commands-im-erzeugten-projekt)
- [Architektur & Aufbau](#-architektur--aufbau-dieses-ordners)
- [Wissensgrundlage](#-worauf-das-alles-fußt-die-wissensgrundlage)
- [FAQ](#-faq)

---

## 🎯 Das Problem, das er löst

Die meisten Claude-Code-Projekte starten chaotisch: kein Plan, keine Spec, kein Gedächtnis, keine
Verifikation. Nach ein paar Sessions weiß niemand mehr, **warum** etwas so gebaut wurde, Claude
wiederholt alte Fehler, der Kontext quillt über, und „mach es besser" führt ins Leere.

Anthropics eigenes Applied-AI-Team hat in sechs Workshop-Talks gezeigt, **wie man es richtig macht**:
Interview statt Raten, Evals statt Bauchgefühl, Skills statt Mega-Prompts, sparsame Subagenten,
Verifikation ins Artefakt, ein wachsendes Gedächtnis. Das ist alles bekannt — aber **kaum jemand setzt
es konsequent von Anfang an um**, weil es Disziplin und Wissen über viele kleine Claude-Code-Features
erfordert.

**Genau das automatisiert der Prompt Master.** Er gießt diese Best Practices in ein reproduzierbares
Setup — einmal interviewen, einmal scaffolden, und dein Projekt ist von Tag 1 an „so aufgesetzt, wie
es die Profis machen".

---

## 🌟 Warum der Prompt Master so gut ist

### 1. Er **interviewt**, statt zu raten
Statt dich ein Formular ausfüllen zu lassen, führt er ein echtes Gespräch — frei beschreiben lassen,
zurückspiegeln, gezielt offen nachfragen (nach **Vergleichen, Beispielen, Bildern**). Das folgt der
*Bitter Lesson*: Das Modell holt Anforderungen besser aus dir heraus, als du sie vorab formulieren
kannst. Multiple-Choice nur dort, wo es wirklich ein Entweder-oder ist. → Ergebnis: eine **echte
Spec**, die du bestätigst, bevor irgendetwas gebaut wird.

### 2. Er baut **schlank und verifizierbar**
Jeder PLAN-Schritt hat ein **Gate** (ein prüfbares Erfolgskriterium). Nichts gilt als „fertig", bevor
es nicht grün ist. QA ist eine **Bug-Jagd, kein Bestätigungsschritt** („Nimm an, es gibt Probleme —
finde sie."). Reviews liefern **erst Befunde, dann Verdict** (weil LLMs autoregressiv sind und sonst
ihre eigene Note nur noch rationalisieren).

### 3. Er nutzt **intelligentes Modell-Routing** (spart Geld, hält Qualität)
- **Opus orchestriert** (Alias `opus` → aktuell Opus 5) — plant, delegiert, verifiziert, entscheidet.
- **Sonnet-Subagenten** (`sonnet` → Sonnet 5) erledigen klar spezifizierte Routine und normales Coding.
- Bei einem **gescheiterten Gate eskaliert** der Subtask automatisch auf Opus.
- „Effizienz vor roher Power": erst billig versuchen, gezielt eskalieren.

### 4. Er gibt dem Projekt ein **Gedächtnis** (Obsidian-Vault)
Entscheidungen, Lessons-Learned und Referenzen landen in einem **Obsidian-kompatiblen Markdown-Vault**
— mit `area`-Scoping, Wikilinks und einem Index. Der eingebaute **`/dream`-Befehl** pflegt diesen Vault
(dedupliziert, prüft Staleness, baut den Index neu) — das lokale Pendant zu Anthropics „Dreaming".

### 5. Er hält den **Kontext sauber**
Jeder Subagent bekommt **nur** seinen Auftrag + die für seine Rolle/`area` relevanten Regeln und
Lessons — nie den ganzen Vault. Das verhindert die häufigste Fehlerquelle: widersprüchlicher,
überfüllter Kontext (der wie ein Modellfehler aussieht, aber keiner ist).

### 6. Er ist **eigenständig nach der Übergabe**
Die erzeugte `CLAUDE.md` enthält einen „▶ Weitermachen"-Abschnitt. Du öffnest den Zielordner, sagst
„mach weiter" oder `/next` — das Projekt **weiß selbst**, was zu tun ist. Kein externes Werkzeug nötig.

### 7. **Er verbessert sich selbst** ⭐
Das Alleinstellungsmerkmal: Der Prompt Master wendet seine eigene Methodik **auf sich selbst** an. Er
führt einen **Meta-Vault** über seine eigenen Läufe, testet seinen Output mit einem frischen Subagenten
(„Claude B testet"), und lernt per **`/retro`** aus jeder Reibung. Über die Zeit wird er nicht nur
erinnerungsreicher, sondern **strukturell besser** — bewährte Erkenntnisse wandern fest in seine
Methodik. → [Details unten](#-der-selbstverbesserungs-loop-das-besondere).

---

## 🧰 Was er konkret kann

| Fähigkeit | Was das heißt |
|---|---|
| **Gesprächiges Intake** | Interviewt dich, bis eine bestätigte Spec steht — fragt aktiv nach Beispielen/Vergleichen/Bildern. |
| **Vollständiges Scaffolding** | Legt im Zielordner die komplette Projektstruktur an (Code-Hierarchie, Configs, Vault, Git). |
| **Modell-Routing** | Richtet Opus-Orchestrator + Sonnet-Subagenten + Eskalations-Gates ein. |
| **Verifikations-Gates** | Jeder Plan-Schritt bekommt ein maschinell/visuell prüfbares Erfolgskriterium. |
| **Agent-Roster** | Baut bei Bedarf `builder` / `reviewer` / `researcher` mit passendem Modell, Effort & Tool-Limits. |
| **Obsidian-Vault** | Erstellt das lange Gedächtnis (Decisions, Lessons, Sources, Index, `/dream`-Pflege). |
| **Custom Commands** | `/next` `/gate` `/lesson` `/dream` `/handover` — die reproduzierbare Arbeitsschleife. |
| **Hooks & Permissions** | `.claude/settings.json` mit Auto-Format, Secrets-Schutz und Allowlist für autonome Läufe. |
| **Git ab Tag 1** | Initialisiert ein Repo, Regel: Commit nach jedem bestandenen Gate. |
| **Skill-/Tool-Disziplin** | Built-ins zuerst, dann Primitives, Skills nur bei wiederkehrendem Bedarf — gegen Wildwuchs. |
| **Selbst-Lernen** | Meta-Vault + Smoke-Test + `/retro` → lernt aus eigenen Läufen. |

---

## 🚀 So benutzt du ihn

1. **Öffne diesen Ordner** (`Prompt_Master`) in VSCode.
2. Starte eine **neue Claude-Code-Session**. Empfehlung: **Fable 5.1** (`/model fable`; im Max-Abo bis 50 % des
   Wochenlimits enthalten, im Pro-Abo nur gegen Credits) oder **Opus 5** (`/model opus`), **Auto Mode** (Default),
   **`/effort high`**.
3. Claude lädt automatisch die `CLAUDE.md` und wird zum **Prompt Master**.
   *(Falls nicht: sag „lies die CLAUDE.md in diesem Ordner".)*
4. **Beschreib dein Projekt** in eigenen Worten. Er fragt gesprächig nach, fasst die **Spec** zusammen
   und lässt sie dich bestätigen.
5. Er fragt nach dem **Zielordner** → du gibst ihn an → er **erstellt dort alles**.
6. **Öffne den Zielordner** in einer neuen Session und sag „mach weiter" oder `/next`.
   Den `vault/`-Ordner öffnest du in Obsidian als neuen Vault.

> Wenn du den Prompt Master **nicht** nutzt, ist Claude einfach ganz normal — dieses System wirkt
> **nur**, wenn du in diesem Ordner arbeitest.

---

## 🧭 Die 4 Phasen im Detail

| Phase | Was passiert | Output |
|---|---|---|
| **0 — Intake** | Gesprächiges Interview, bis die Spec steht. Frei beschreiben → zurückspiegeln → gezielt offen nachfragen → bestätigen. | `spec.md` (bestätigt) |
| **1 — Scaffold** | Zielordner klären & prüfen → Tech festziehen → Hierarchie + Kern-Dateien anlegen → Git initialisieren. | Komplette Projektstruktur |
| **2 — Orchestration** | Modell-Routing (Opus↔Sonnet), Verifikations-Gates, Agent-Roster, Rückgabe-Vertrag für Subagenten. | Routing-Policy, Agents, Gates |
| **3 — Memory** | Obsidian-Vault aufsetzen, Lessons-/Decisions-Disziplin, `/dream`-Pflege. | `vault/` (Obsidian-ready) |
| **→ Übergabe** | **Smoke-Test** des Outputs (frischer Subagent), Zusammenfassung, Übergabe, **`/retro`**. | Lauffähiges, eigenständiges Projekt |

Die Methodik je Phase liegt in `references/` und wird **erst bei Phasenbeginn** gelesen
(*progressive disclosure* — nicht alles vorab in den Kontext).

---

## 📦 Was im Zielordner entsteht

```
<dein-projekt>/
  CLAUDE.md            # das "Gehirn" mit "▶ Weitermachen"-Abschnitt → Projekt läuft eigenständig
  spec.md              # die bestätigte Spec aus Phase 0
  PLAN.md              # MVP in kleine, je verifizierbare Schritte zerlegt (jeder mit Gate)
  src/                 # bzw. engine-/sprachspezifische Code-Struktur
  vault/               # Obsidian-Vault = langes Gedächtnis (decisions/lessons/sources/index/log)
  .claude/
    settings.json      # Permissions-Allowlist (autonome Gates) + Hooks (Format/Secrets-Schutz)
    commands/          # /next /gate /lesson /dream /handover
    agents/            # builder / reviewer / researcher (nur bei Bedarf)
  .gitignore           # projekttypgerecht
  + Git-Repo           # initialisiert; Commit nach jedem bestandenen Gate
```

Ein **vollständiger Beispiel-Output** liegt zum Anschauen unter
`<separater Projektordner>` (ein Space-Colony-Browserspiel).

---

## 🧠 Der Selbstverbesserungs-Loop (das Besondere)

Der Prompt Master predigt seinen Projekten Lessons-Learned, Hill-Climbing und `/dream` — und **wendet
genau das auf sich selbst an**. Ohne diesen Loop würde jeder Scaffolding-Lauf bei null starten.

**Woher „weiß" er, was gut/schlecht lief?** Aus drei Signalquellen:

1. **Selbst-Retro** (subjektiv, sofort) — er registriert Reibung im Lauf (musstest du etwas 2× erklären?
   Wurde die Spec abgelehnt? Passte ein Platzhalter nicht?) und hält sie per **`/retro`** fest.
2. **Dein Feedback** (das stärkste Signal) — explizite Kritik/Lob wird wörtlich übernommen.
3. **Smoke-Test + verzögerte Nachfrage** (objektiv) — ein **frischer, read-only Subagent** testet den
   erzeugten Output vor der Übergabe (Vollständigkeit, keine `{{…}}`-Leichen, Konsistenz,
   `/next`-Trockenlauf). Und beim nächsten Start fragt er: „Wie lief das letzte Projekt?"

```
Start → Meta-Lessons lesen (nicht 2× denselben Fehler machen)
  → Phasen 0–3
  → Übergabe: Smoke-Test (objektiv) → Befunde fixen
  → /retro: Reibung + Feedback + Smoke-Befunde → meta/lessons/
  → bewährt sich ein Muster ≥2× → FEST in references/templates einbauen
```

Der letzte Schritt ist der Kern: Eine Lesson ist nur ein Merkzettel — sobald sich ein Muster mehrfach
bewährt, wird es **fest in die Methodik gebaut** und ist dann gebaut statt nur gemerkt. So wird das
Werkzeug über Läufe **strukturell besser**.

Gespeichert im **Meta-Vault** (`meta/`): `index.md` (Katalog), `log.md` (ein Eintrag pro Lauf),
`lessons/` (eine Erkenntnis pro Datei). Ausgelöst über **`/retro`** + den Smoke-Test bei der Übergabe.
Methodik: `references/self-improvement.md`.

---

## ⌨️ Die Commands im erzeugten Projekt

| Command | Zweck |
|---|---|
| `/next` | Nächsten PLAN-Schritt komplett abarbeiten (Schritt → Routing → Gate → Vault → Commit). |
| `/gate` | Verifikation + adversarialer Review des aktuellen Stands. |
| `/lesson <text>` | Erkenntnis strukturiert in den Vault schreiben (mit `area`-Scoping). |
| `/dream` | Vault-Pflege (dedupen, Staleness, Index neu bauen) — alle ~10 Sessions. |
| `/handover` | Sauberer Sitzungsabschluss (Status, Log, Übergabe-Notiz). |

**Tipp:** Nach den ersten 1–2 Sessions im erzeugten Projekt **`/fewer-permission-prompts`** ausführen —
das generiert aus echter Nutzung eine Allowlist und reduziert Permission-Stopps.

Im Prompt-Master-Ordner selbst gibt es zusätzlich **`/retro`** (Selbst-Retro nach einem Lauf).

---

## 🏗️ Architektur & Aufbau (dieses Ordners)

```
Prompt_Master/
  CLAUDE.md                 # das "Gehirn" — wird beim Öffnen automatisch geladen
  references/               # Methodik je Phase (progressive disclosure — bei Bedarf gelesen)
    phase-0-intake.md       #   gesprächiges Interview (+ Talk-Prompt-Patterns)
    phase-1-scaffold.md     #   Zielordner + Struktur + Dateien + Git + Vault
    phase-2-orchestration.md#   Modell-Routing + Gates + Triage + Rückgabe-Vertrag
    phase-3-memory.md       #   Obsidian-Vault + Lessons + /dream
    capability-rubric.md    #   Task-Typ → Modell/Effort (+ opusplan)
    skills-and-agents.md    #   Tools/Skills/Commands/Agents finden & bauen
    power-features.md       #   verifizierte Claude-Code-Mechanik (Hooks, Commands, CI …)
    evals.md                #   Gates/Evals/QA-Loop/Judge-Regeln (wörtliche Patterns)
    tool-skill-authoring.md #   wie man Skills/Tools GUT baut (Anthropic-Best-Practices)
    self-improvement.md     #   Meta-Loop: wie der Prompt Master aus eigenen Läufen lernt
  templates/                # Vorlagen, die in den ZIELordner geschrieben werden
    project-CLAUDE.md.template
    spec.md.template
    PLAN.md.template
    settings.json.template  #   Permissions-Allowlist + Format-Hook
    commands/               #   /next /gate /lesson /dream /handover
    agents/                 #   builder / reviewer / researcher
    vault/                  #   Obsidian-Vault-Gerüst
  meta/                     # Meta-Vault: das Gedächtnis des Prompt Masters ÜBER SICH SELBST
    README.md · index.md · log.md · lessons/   #   gefüllt von /retro
  .claude/
    commands/retro.md       # Selbst-Retro des Prompt Masters
  knowledge/                # Quelle der Best Practices (die Wissensbasis)
  README.md                 # diese Datei
```

**Design-Prinzip:** Die `CLAUDE.md` ist bewusst kurz (sie wird *immer* geladen). Alle Details liegen in
`references/` und werden **erst bei Bedarf** gelesen — exakt die *Progressive Disclosure*, die das
System auch seinen Kindern beibringt.

---

## 📚 Worauf das alles fußt (die Wissensgrundlage)

Im Ordner `knowledge/` liegt die destillierte Quelle — sechs Workshop-Talks des **Applied-AI-Teams von
Anthropic** plus ergänzende Best Practices:

- **Managed Agents** — Hände vom Gehirn trennen (Durability, Security, Latenz).
- **Tool/Skill/Subagent** — mit menschenähnlichen Primitives starten; Tool-Hierarchie; Skills für
  Progressive Disclosure; Subagenten sparsam; Code-Ausführung > Daten in den Kontext laden.
- **Hill-Climbing auf Evals** — Baseline → ändern → neu messen; Claude zum Triagieren nutzen.
- **Evals for taste** — eigene Evals statt Benchmarks; Code-/Judge-/Human-Grader; Judge: erst Gründe,
  dann Score; QA als Bug-Jagd.
- **Memory + Dreaming** — Filesystem-Memory + async, non-destruktives, exhaustives Dreaming.
- **How we Claude Code** — Interview statt Überspezifikation; Specs als HTML; Verifikation agent-nativ
  ins Artefakt; Auto Mode, Effort, Screenshots.

Dazu **Karpathys 4 Regeln**: Think Before Coding · Simplicity First · Surgical Changes · Goal-Driven
Execution. Vertiefung: `knowledge/WISSENSDATENBANK-Claude-Code.md` und `knowledge/00-ZUSAMMENFASSUNG.md`.

---

## ❓ FAQ

**Baut der Prompt Master mein Projekt in *diesem* Ordner?**
Nein. Dieser Ordner ist nur das Werkzeug. Er schreibt **immer in einen separaten Zielordner**, den du
nennst und bestätigst — nie in `Prompt_Master` selbst.

**Brauche ich Obsidian?**
Nein, aber es lohnt sich. Der Vault ist reines Markdown und funktioniert auch ohne. Mit Obsidian
bekommst du Graph-Ansicht und Wikilink-Navigation gratis dazu.

**Welches Modell soll ich nehmen?**
Für die Meta-Arbeit: **Fable 5.1** (sofern das Abo es trägt) oder **Opus 5**, Auto Mode, `/effort high`
(Review/Verifikation → `max`; Coding/Agentic darf `xhigh`). Budget-Alternative: `/model opusplan` (Opus plant,
Sonnet führt aus). Stand + Verfallsdatum: `references/capability-rubric.md`.

**Was, wenn die `CLAUDE.md` nicht automatisch geladen wird?**
Sag einfach „lies die CLAUDE.md in diesem Ordner" — dann übernimmt der Prompt Master.

**Wird der Prompt Master wirklich besser über die Zeit?**
Ja — sofern du `/retro` am Laufende laufen lässt. Dann sammelt er Meta-Lessons, und bewährte Muster
wandern fest in seine Methodik. Ohne `/retro` bleibt er auf dem aktuellen Stand (verliert aber nichts).

---

## 🔮 Späterer Ausbau

- **llm_wiki** auf den `vault/` zeigen lassen → Knowledge-Graph + semantische Suche via MCP.
- Das bewährte Setup als **Plugin** paketieren (Commands + Agents + Hooks + Skills teilbar machen).
- **CI-Gates** via `claude -p` (headless, nightly) — siehe `references/power-features.md` §7/§12.

---

*Gebaut aus den Best Practices der Claude-Code-Talks + Karpathys Regeln + Obsidian-Methodik.
Der Prompt Master ist das einzige Setup, das diese Disziplin von Sekunde 1 erzwingt — und das aus
seinen eigenen Läufen lernt.*
