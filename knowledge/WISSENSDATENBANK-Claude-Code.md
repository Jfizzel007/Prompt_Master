# 📚 Wissensbasis: Claude Code & Agenten-Entwicklung

> **Zweck:** Strukturiertes Fundament aus den „Code with Claude (London)"-Workshops des Anthropic **Applied-AI-Teams**. Dient als Grundlage für späteren Aufbau. Erweiterbar — siehe **Teil V** für eigene/weitere Infos.
>
> **Stand:** 2026-06-08 · **Quellen:** 6 Talks (Transkripte per Groq Whisper, englisch). Modellnamen wie im Original (Opus 4.7, Sonnet 4.6/4.5, Opus 4.5).
>
> **So nutzt du dieses Dokument:** Teil I = Detailnotizen pro Talk (mit Timestamps zum Nachschlagen). Teil II = thematische Synthese über alle Talks. Teil III = schnelle Entscheidungs-/Befehlsreferenz. Teil IV = Begriffe. Teil V = leer für Ergänzungen.

---

## Inhaltsverzeichnis
- [Teil I — Detailnotizen pro Talk](#teil-i--detailnotizen-pro-talk)
  - [1. Ship your first Managed Agent](#1--ship-your-first-managed-agent)
  - [2. Tool, Skill, or Subagent?](#2--tool-skill-or-subagent-)
  - [3. Agent Battle: Diamonds](#3--agent-battle-mine-the-most-diamonds)
  - [4. Evals for taste](#4--evals-for-taste)
  - [5. Agents that remember](#5--agents-that-remember)
  - [6. How we Claude Code](#6--how-we-claude-code)
- [Teil II — Thematische Wissensbasis](#teil-ii--thematische-wissensbasis)
  - [A. Prompting & Spec-Erstellung](#a-prompting--spec-erstellung)
  - [B. Context Engineering](#b-context-engineering)
  - [C. Tools vs. Skills vs. Subagents](#c-tools-vs-skills-vs-subagents-entscheidungsframework)
  - [D. Evals & Hill Climbing](#d-evals--hill-climbing)
  - [E. Memory & Dreaming](#e-memory--dreaming)
  - [F. Verifikation (agent-nativ)](#f-verifikation-agent-nativ)
  - [G. Managed-Agents-Architektur](#g-managed-agents-architektur)
- [Teil III — Cheat-Sheets & Frameworks](#teil-iii--cheat-sheets--frameworks)
- [Teil IV — Glossar](#teil-iv--glossar)
- [Teil V — Ergänzungen / weitere Infos](#teil-v--ergänzungen--weitere-infos)

---
---

# Teil I — Detailnotizen pro Talk

## 1 — Ship your first Managed Agent
**Speaker:** Isabella He (Applied AI) · **Länge:** 37:09 · **Quelle:** youtube.com/watch?v=19HDQ9HppOA · **Transkript:** `01-ship-managed-agent.txt`

**Kernthese:** Claude Managed Agents (CMA) sind der schnellste Weg zu produktionsreifen Agenten, weil Anthropic den Harness übernimmt.

### Plattform-Evolution (warum CMA existiert)
| Stufe | Was du bekommst | Was DU selbst machst |
|---|---|---|
| **Messages API** (2023) | roher Modellzugriff (Tokens in/out) | ALLE Primitives: Agent-Loop, Context-Mgmt, Compaction, Caching |
| **Agent SDK** | Harness, ruft Claude Code programmatisch auf | Hosting, Scaling, Container-Sicherheit |
| **Managed Agents (CMA)** | Harness + Sandboxing + Observability + Tool-Runtime + Scaling | nur noch Task- & Agent-Konfiguration, Custom-Tool-Logik, Domänenwissen |

→ Teams sind **10–15× schneller** in Produktion.

### Warum „managed" wertvoll ist (Harness muss mit Modell mitwachsen)
- Bsp. „context anxiety": **Sonnet 4.5** brach Tasks zu früh ab (obwohl Kontext-Fenster noch Platz hatte) → man baute Gegenmaßnahmen in den Harness → **Opus 4.5** hatte das Verhalten nicht mehr → eigene Harness-Arbeit wurde obsolet. CMA pflegt das für dich (Compaction, Caching, Stopping-Behavior …).

### 3 Kern-Ressourcen [~6:00]
- **Agent** = Persona + Capabilities = das **Gehirn** (System-Prompt, Modell, MCP-Server, Skills).
- **Environment** = Container zum Handeln = die **Hände**.
- **Session** = bindet Agent+Environment, streamt Events an den User.

### Schlüssel-Designentscheidung: Hände vom Gehirn trennen [~7:30]
- **Agent-Loop läuft serverseitig** → Laptop zuklappen / Hard-Refresh → State bleibt (Durability/Reliability).
- **Security:** Agent kommt nicht an Credentials ohne Verschlüsselung (Decoupling vom Sandbox).
- **Latenz:** kein Container-Spin-up pro Session → **>90 % weniger Time-to-First-Token (P95)**.
- (Gegenmodell: Claude Code koppelt Loop+Tools bewusst eng, weil der Agent volle FS-Rechte braucht.)

### Sessions sprechen in EVENTS, nicht Tokens-in/out [~17:00, ~28:30]
- Events = User-Message, Tool-Call, Agent-Antwort → in Session-Logs **angehängt**.
- Vorteile: Observability-Konsole; einfaches **Resume**; Container-Ausfall ≠ Loop-Neustart.
- **Session-States:** idle → running → rescheduling (Retry) → terminated (Fail). **Webhooks** können Sessions starten/resumen (Reaktion auf externe Events).

### Praxis-Erkenntnisse (SRE-/Incident-Response-Demo)
- „So viel Daten an den Agenten wie möglich" — **Context Engineering ist der Haupthebel**, wo Entwickler die meiste Zeit verbringen.
- **Runbook-Skill:** dem Agenten dieselben Materialien geben wie einem Menschen (Runbooks, Postmortems).
- Lokale Tools (`get_metrics` aus JSON) → später 1:1 gegen Datadog tauschbar (gleiches Wire-Protokoll).
- Session-Löschung = Security-Feature (Daten aus allen Logs entfernt).
- Endstufe gedacht: Agent darf Codebase ändern, PR aufmachen → Mensch = nur noch Oversight.

### „Beyond the basics" (out-of-the-box bei CMA) [~33:00]
- **Sub-Agents** (Orchestrator + eigene Kontextfenster, Parallelisierung).
- **Memory + Dreaming** (selbstverbessernde Agenten, → Talk 5).
- **Outcomes:** Rubric für gewünschtes Ergebnis definieren statt nur Tool-Calls.
- **Vaults:** verschlüsselte Credentials pro User/Session (baut auf Hände/Gehirn-Trennung).
- **Webhooks, fein-granulare Permissions, MCP-Server-Controls, MCP-Tunnels (private MCP), Console Agent Builder.**

---

## 2 — Tool, Skill, or Subagent? ⭐
**Speaker:** Will (Applied AI) · **Länge:** 45:06 · **Quelle:** youtube.com/watch?v=mWvtOHlZM-I · **Transkript:** `02-tool-skill-subagent.txt`

**Kernthese:** Agenten wachsen über Zeit zu komplex und regredieren. Mit den **richtigen Primitives** + **Eval-Hill-Climbing** stellt man Leistung wieder her.

### Das Problem („StockPilot", Inventar-Management) [~1:00–9:00]
- Über Zeit „angeschraubt": System-Prompt **~400 Zeilen**, **12 Tools** (3 davon Wrapper um Subagents), Eval fiel auf **62–83 %**.
- 3 typische Fehlerklassen:
  - **R8:** zwei Policies in verschiedenen Prompt-Teilen widersprechen sich → Modell nutzt falschen Promo-Multiplikator (1.35 statt 3.1). → **Kontext-Problem, kein Modellproblem.**
  - **F2:** Kommunikationsbruch **Subagent ↔ Orchestrator** = häufigste Fehlerquelle.
  - **F1:** Agent kommt ans Ziel, aber ineffizienter Pfad → Eval failt auf Effizienz.

### ⭐ Zentrale Regel: mit menschenähnlichen Primitives starten [~26:00]
> „Wenn du zur Arbeit kommst: Computer, Dateisystem, Browser/Websuche, Code schreiben & ausführen. Genau das gibt Claude Code dem Modell."
- **Foundational Tools immer zuerst:** Code-Ausführung (bash), Dateisystem-Navigation, To-Do-Liste, Websuche.
- Erst diese geben → bei Bedarf entfernen → **dann** Custom-Tools.
- Vorteil: neues, besseres Claude „reinstecken" → nutzt dieselben Primitives besser (kein Umbau).

### Code-Ausführung statt Daten in den Kontext [~27:00, ~33:50]
- Statt ganze CSV in den Kontext → bash/Python-Tool: Claude schreibt Script, liest nur Ergebnis.
- Messbar: Token-Verbrauch **>200.000 → drastisch runter**, Kosten + Laufzeit runter.
- „Mehr Turns sind okay, wenn Tokens/Kosten sinken."

### Tool-Hierarchie (Reihenfolge der Wahl) [~31:00–33:40]
1. **Claude-Code-Primitives** (web search, code execution, file system) — bei CMA **standardmäßig** dabei.
2. **Custom Local Tools** — nur für diesen Agenten.
3. **MCP** — **erst** wenn mehrere Clients/Agenten denselben **standardisierten, governten** Tool-Satz brauchen. ⚠️ Nicht zu MCP rennen: chaotische, überlappende MCP-Server **verschmutzen Kontext**.
4. **Code-Execution als Tool-Ersatz:** Claude CLIs/APIs per Code aufrufen lassen → flexibler, weniger Kontext-Ballast.

### Skills = Progressive Disclosure [~22:00–25:00]
- Skill = **verpackte, komponierbare Info**, die Claude **nur bei Bedarf** in den Kontext zieht.
- **System-Prompt nur** für Infos, die Claude **immer** (task-unabhängig) braucht.
- Situatives → Skills: Policies, Prozeduren, Brand/UI-Komponenten, Testprozesse, Forecasting-Regeln.
- Ergebnis: System-Prompt **400 → ~15–50 Zeilen** → weniger Verschmutzung, mehr Flexibilität.

### Subagents — nur in 2 Fällen [~35:50–40:00]
1. **Viel Claude auf ein Problem** (Parallelisierung): Deep Research, Websuche, Codebase-Exploration.
2. **Frischer Blick / Trennung:** Autor ≠ Reviewer → separater **Code-Review-Subagent** ohne Kontext des Autors. Ebenso Forecasting getrennt halten (Haupt-Kontext soll es nicht verzerren).
- Bei CMA: **Callable Agents** (managed subagents) statt „Subagent-als-Tool" → saubere Observability/Logging + bessere Orchestrator-Kommunikation.
- Trend: Da Frontier-Modelle stärker werden → Subagents oft **streichen** und Fähigkeit in den Haupt-Orchestrator ziehen.

### Hill Climbing auf Evals (Anthropic-Kernworkflow) [~10:00, ~14:00, ~44:00]
1. Baseline messen → 2. Architektur ändern → 3. Evals erneut → 4. iterieren.
- **Claude Code zum Triagieren** der Eval-Fehler nutzen (Themen/Root-Causes finden lassen).
- Evals mitwachsen lassen, wenn Produktfähigkeit wächst.
- Eval-Setup: 12 Tasks, 5 Grader-Typen, „R"=Regression (single-turn), „F"=Failure mode (multi-turn). Deterministisch (Turn-Count/Latenz/Tokens) + LLM-as-Judge (Ton/Stil/Qualität).

### Endarchitektur nach Sanierung [~40:50]
Orchestrator auf CMA · **3 Tools** (bash/read/write) · System-Prompt **15 Zeilen** · Business-Logik in **Skills** · **1** Forecasting-Subagent behalten → Eval **→ 92 %**, Tokens/Kosten runter.

### Setting-Tipp
**Opus 4.7 + `/effort xhigh`** als Default („set it and forget it").

---

## 3 — Agent Battle: Mine the most diamonds
**Speaker:** Ben & Jeff (Applied AI) · **Länge:** 8:45 · **Quelle:** youtube.com/watch?v=dxqX_6ciVQA · **Transkript:** `03-agent-battle-diamonds.txt`

**Format:** Live-Wettbewerb — Agent mined Minecraft-Diamanten (Mind-Flayer-Bot, MCP-Tools: MineBlock/Jump/GoNearThings, **keine Visuals**). Praktische Demo von CMA-Deploy + Hill Climbing.

### 3 Lernziele
1. Managed Agent **bauen & deployen** (Anthropic-Infra, vorkonfiguriert).
2. **Einfluss der Agent-Konfiguration** spüren: System-Prompt, Modell-String, Skills, MCPs.
3. **Hill Climbing auf Evals** — der interne Verbesserungsprozess.

### Mechanik / Takeaways
- Stellhebel in `myagent.py`: **Modell · System-Prompt (anfangs leer) · Skill (mitgeliefert oder eigen) · MCP-Server.**
- Bewertung = **Diamanten-zu-Token-Verhältnis** (Ties via Token-Effizienz) → zwingt zu **schlankem System-Prompt** statt „schwerstes Modell reinwerfen".
- Schnell iterieren: **5-Min-Runs** + **~1-Min-Eval-Set**; Run mit **Ctrl-C** killbar; gleicher Seed/Starter-Kit für alle.
- Mitgelieferter **Cloud-Code-Skill** hilft beim Setup.
- Ergebnis: 19–20 Diamanten. **Effizienz schlägt rohe Power.**

---

## 4 — Evals for taste ⭐
**Speaker:** (Evals-Spezialist, Applied AI) · **Länge:** 39:16 · **Quelle:** youtube.com/watch?v=v9FTCvkV_a0 · **Transkript:** `04-evals-for-taste.txt`

**Kernthese:** Eigene Evals bauen — besonders für **subjektive Qualität („taste")**. Beispiel: Slide-Generierungs-Agent.

### Warum eigene Evals [~4:00–7:00]
- Öffentliche Benchmarks (**SWE-bench, Terminal-Bench, Tau-Bench, BrowseComp, OSWorld, ARC-AGI-2**) messen generische Fähigkeiten — **nicht deinen** Use-Case.
- Ohne Evals: nur reaktiv, „flying blind", Vibes nicht actionable, Regressionen unsichtbar, Fix erzeugt neue Bugs.
- Mit Evals: Erfolg **definieren**; neue Modelle schneller adoptieren; Probleme **vor Launch** sehen.

### Die 3 Grader-Typen [~9:00–12:30]
1. **Code-Grader (deterministisch):** String/Regex/Fuzzy, statische & Tool-Call-Checks. ✅ schnell/billig/deterministisch ❌ spröde, wenig Nuance. Bsp: Emoji-Count, Slide-Count, Shapes/Clutter, Fontgröße.
2. **Model-Grader (LLM-as-Judge):** Rubric, Score 0–5. ✅ flexibel/skalierbar/nuanciert ❌ nicht-deterministisch/teurer/braucht Kalibrierung.
   - **Pairwise Comparison** (welches von 2 ist besser & warum) — unterschätzt.
   - **Multi-Judge Consensus** (best-of-3, Mehrheit) — mehr Compute → mehr Determinismus.
3. **Human-Grader:** teuer/langsam, aber höchste Qualität. Für A/B-Tests & Spot-Checks.

### ⭐ Judge-Schlüsseltrick: Reihenfolge (Score zuletzt!) [~35:30]
LLMs sind **autoregressiv**: gibt der Judge **zuerst die Zahl** aus, rationalisiert er sie danach (jede „4" wird als 4 begründet). → **Erst Gründe/Pros/Cons sammeln, DANN den Score.** Immer Begründungen verlangen.

### Hill-Climbing-Loop am Slide-Agent [~20:00–32:00]
1. Simpler Prompt → hässliche Slides (Emojis, Overlaps, Mini-Fonts, „$"-Artefakte).
2. Failure Modes per Grader finden → System-Prompt anreichern: **Typografie-Größen** (Title/Header/Body/Caption), **Layout & Dichte** („keep body concise, breathing room, left-align"), **„avoid AI-generated tells"** (keine Deko-Emojis, keine dünnen Akzentlinien).
3. Neue Anforderung (jedes Slide ≥1 Diagramm/Chart als echtes Bild) → Prompt updaten → neu bewerten.
4. **QA-Loop** (transversal nützlich): Creator-Agent ↔ Kritiker-Agent. Prompt-Muster: *„Required QA loop. Assume there are problems, your job is to find them. Approach QA as a bug hunt, not a confirmation step."* Bei Slides: zu Bildern rendern, jedes selbst inspizieren, fixen, neu rendern; nicht stoppen bis ≥1 fix-and-verify-Zyklus.
5. **Modell-Hebel:** Sonnet → **Opus 4.7** mit **simplem** Prompt → sofort besser (keine Emojis, lesbare Fonts). Das Modell „weiß" was ein gutes Slide ist.

### Evals sind ein lebendes Artefakt [~20:30, ~33:00]
- Nicht einmalig. **„Saturation"** = Eval liefert keine actionable Info mehr.
- Kalibrierung von Judges ist fragil → echte Zeit investieren.
- Warnzeichen: Judge gibt 4–5 für schlechte Slides, oder **5 für ein nicht vorhandenes Bild** → **Grader misst das Falsche** → nachschärfen (Ankerbeispiele „0 = awful" + Bereichsbeschreibungen geben).
- Bei nuancierten Domänen (z. B. Legal-Summary): mehrere Grader + Refute-Agent gegen Halluzinationen.

---

## 5 — Agents that remember
**Speaker:** Kevin (Engineer, Anthropic) · **Länge:** 28:42 · **Quelle:** youtube.com/watch?v=geUv4CjPpxI · **Transkript:** `05-agents-that-remember.txt`

**Kernthese:** Agenten Gedächtnis über Sessions geben — **Memory Stores** + **Dreaming**. Baut auf CMA (Agent/Environment/Session) auf.

### Problem
Sessions sind **isoliert** → kein Wissenstransfer (Demo: Session 1 erzählt etwas, Session 2 weiß nichts).

### Memory Store [~6:00–13:00]
- Persistenter, **dateisystem-artiger** Store; als Resource an Sessions gemountet; Modell hat **Read/Write-Tools**.
- Bewusst Filesystem, weil mächtig: **`bash`** zum Erkunden, **`grep`** für Keywords, Dateien lesen.
- Beliebig viele Stores; Grenzen selbst definieren (pro User/Workspace/Org).
- **Mount-Parameter:** `prompt` (steuert, was erinnert/geschrieben wird) · `access` (`read_write` default / `read_only`).
- Memory-Files **versioniert**; per CLI/Console auflisten, editieren, manuell befüllen.
- Demo: Agent schreibt in `sessions.md`; spätere Session nutzt `grep CMA` und findet alles wieder.

### Dreaming [~14:00–22:00]
- **Asynchroner Batch-Job** (API/Console), läuft über Input-Memory-Store + Menge von Session-Transkripten.
- **Multi-Agent-Harness:** Orchestrator spawnt **1 Subagent pro Input-Session** → **exhaustive by design** (bei 100 Transkripten nichts übersehen).
- Tut: **Fact-Checking, Anreichern** (Daten/IDs/Details), **Organisieren/Deduplizieren, Staleness-Check**, erzeugt **Index-Datei** mit Slugs für schnellen Zugriff.
- **Non-destruktiv:** klont Input → **Output-Memory-Store**; Console zeigt **Diff**; Human-in-the-Loop-Review.
- Modell: **Opus 4.7** (Qualität) oder **Sonnet 4.6** (günstiger); Tokens bewusst hoch, aber **~95 % Cache-Hit-Rate**; **Batch-Discount (~50 %)** geplant.
- Mehr Details merken hilft Zukunfts-Sessions (man weiß vorher nicht, was gebraucht wird); Dreaming räumt später auf.

### 3 komponierbare Schichten
**Session** (isoliert, ephemer) → **Memory Store** (verbindet Sessions) → **Dreaming** (organisiert/anreichert/verbessert über Zeit, hält Memory beherrschbar & aktuell).

---

## 6 — How we Claude Code ⭐
**Speaker:** Arno (Architect, Applied AI) · **Länge:** 31:43 · **Quelle:** youtube.com/watch?v=IlqJqcl8ONE · **Transkript:** `06-how-we-claude-code.txt` · **Basis:** Tarek's SF-Talk **„The Unreasonable Effectiveness of HTML Files"** (Blogpost).

**Kernthese:** Wie das Cloud-Code-Team intern arbeitet — 3 Ebenen: **Prompten/Spec**, **Verstehen/Planen (HTML)**, **Verifizieren (agent-nativ)**.

### Leitgedanke — Bitter Lesson (Richard Sutton) [~4:00–5:15]
- Je fähiger das Modell, **desto weniger constrainen**.
- **Claude ist oft besser darin, Requirements aus dir herauszuholen, als du darin, sie zu spezifizieren** — Anforderungen sind in dir latent (wie bei Usern: „know it when they see it"). Lass Claude dich interviewen.

### 1) Prompting / Spec [~6:00–10:00]
- ❌ Schlecht: „make it better", „make no mistakes".
- ✅ Gut: Domänen/Interessensbereiche nennen, **Outcome nicht überspezifizieren**, Zielgruppe/Audience benennen, offene Fragen zulassen.
- Claude explizit das **`ask_user_question`-Tool** nutzen lassen → interviewt dich Schritt für Schritt → schreibt daraus die **Spec**. Je länger der Agent läuft, desto wichtiger eine vollständige Spec → iterativ statt vorab alles.

### 2) Verstehen & Planen — HTML statt Markdown [~10:00–13:00]
- Markdown = „lingua franca des AI-Dev-Lifecycle", aber zu lang. **>200 Zeilen liest niemand** (auch Kollegen nicht).
- **HTML-Files**: informationsdichter & ergonomischer — anklickbar, **Screenshots** möglich, via **Playwright MCP** interaktiv.
- Praxis: Claude (Opus 4.7) **mehrere Design-Richtungen als HTML** generieren lassen (z. B. Brutalist / Tokyo / Fintech), durchklicken, Feedback geben.
- Gegen „HTML token-ineffizient": langfristig **weniger Iterationen** durch reiche Spec, auch wenn Einmal-Generierung mehr kostet.

### 3) Verifikation agent-nativ machen (Kern) [~13:00–29:00]
- Ziel: **Verifikation ins Artefakt einbetten**, sodass der Agent sie selbst treibt (auch headless).
- Technik (React-Demo): Komponenten **publizieren State in den DOM** (z. B. `data-verify`-Attribute, `total/done/active`) statt DOM zu scrapen → Verifikation **unabhängig vom App-State**.
- Pro Komponente: **Schemas · Fixtures (bekannte States) · Invarianten** (müssen immer gelten) · **Probes** (drücken bewusst vom Happy Path weg).
- **3 Oberflächen, gleiche Logik:** (a) human-readable **Dashboard**, (b) **agent-first** aus dem Browser (Playwright MCP), (c) **headless/CI** via `run verify` / `bun verify`.
- **Verifikation aufzeichnen:** Clips/Videos → S3 / mit Kollegen teilen = **Beweisbündel**. Das Cloud-Code-Team zeichnet so faktisch **alle Frontend-Änderungen** auf.
- Vieles generiert **Claude für Claude** → skaliert, immer weniger menschliche Touchpoints. Das Neue ist das **Remixen bekannter Primitives**, damit sie **agent-first** nutzbar werden.

### Konkrete Claude-Code-Settings (Team-Empfehlung) [~8:00–9:00, ~26:00, ~30:00]
- **Auto Mode** an (Shift+Tab cyclen) — „You need to be using Auto Mode."
- **`/effort xhigh`** (Default-Empfehlung), optional **`max`**.
- **Fast Mode** (`/fast`): teurer, aber super zum schnellen **Spec-Iterieren**.
- **`/goal`** zum Zielsetzen.
- **Opus 4.7** wegen besserem **Vision-Modell** (Frontend/Screenshots) — **Sonnet hier nicht empfohlen**.
- **Screenshots** regelmäßig an Claude geben (Frontend-Misalignments schwer in Worten).
- Repo: `CWC Workshops` → „how we cloud code" (Phase 1 Interview-Prompt · Phase 2 vier HTML-Design-Richtungen · Phase 3 Verifikations-Framework).

---
---

# Teil II — Thematische Wissensbasis

## A. Prompting & Spec-Erstellung
- **Nicht überspezifizieren** — Domänen/Audience nennen, Outcome offen lassen (Bitter Lesson). [V6]
- **Claude interviewen lassen** via `ask_user_question` → daraus Spec generieren. [V6]
- **Lange Agenten-Runs** brauchen vollständige Specs → Verifikation nach vorn verlagern. [V6]
- **Spec-Format HTML** statt Markdown (dicht, anklickbar, Screenshot/Playwright). [V6]
- **Simpler Prompt + stärkeres Modell** schlägt oft mühsames Prompt-Tuning. [V4]

## B. Context Engineering
- **Haupthebel** für Agenten-Qualität; hier verbringt man die meiste Zeit. [V1, V2]
- **Nicht verschmutzen:** System-Prompt nur Immer-Wissen; Situatives in **Skills** (Progressive Disclosure). [V2]
- **Code-Ausführung statt Daten reinladen:** Script schreiben + Ergebnis lesen → massiv weniger Tokens. [V2]
- **Widersprüche im langen Prompt** = Halluzinationsquelle (≠ Modellproblem). [V2]
- **Memory Stores** für sessionübergreifenden Kontext. [V5]

## C. Tools vs. Skills vs. Subagents (Entscheidungsframework)
**Tool** = einzelne Fähigkeit/Aktion. **Skill** = bei-Bedarf-Wissenspaket. **Subagent** = separater Agent mit eigenem Kontext.

- **Tool wählen,** wenn der Agent eine konkrete Aktion/Integration braucht. Start mit **Claude-Code-Primitives** (bash/FS/websearch/to-do), dann Custom, dann MCP (nur geteilt/governt), ggf. Code statt MCP. [V2]
- **Skill wählen,** wenn Info nur *manchmal* gebraucht wird (Policies, Brand, Prozesse) → raus aus dem System-Prompt. [V2]
- **Subagent wählen,** nur bei (1) Parallelisierung / „viel Claude" oder (2) frischem Blick (Review, Trennung). Sonst in Haupt-Agenten ziehen. Bei CMA: **Callable Agents**. [V2]

→ Schnell-Tabelle in **Teil III**.

## D. Evals & Hill Climbing
- **Eigene Evals** statt nur Benchmarks. [V4]
- **Grader mischen:** Code (deterministisch) + Judge (LLM) + selten Human. [V4]
- **Judge: erst Gründe, dann Score** (autoregressiv!). Multi-Judge-Consensus / Pairwise. [V4]
- **Hill Climbing:** Baseline → ändern → neu messen → iterieren; Claude zum **Triagieren**. [V2, V3, V4]
- **Lebendes Artefakt:** auf Saturation achten, Grader nachschärfen. [V4]
- **QA-Loop:** Creator ↔ adversarieller Kritiker („bug hunt"). [V4]

## E. Memory & Dreaming
- **Memory Store** = Filesystem-Store, Mount mit `prompt` + `access`, versioniert, `bash`/`grep`. [V5]
- **Dreaming** = async, multi-agent, **exhaustive**, **non-destruktiv** (Output-Store + Diff), Index/Dedup/Fact-Check, ~95 % Cache. [V5]
- **3 Schichten:** Session → Memory → Dreaming. [V5]

## F. Verifikation (agent-nativ)
- **State in den DOM** publizieren (`data-verify`) statt scrapen. [V6]
- **Schemas / Fixtures / Invarianten / Probes** pro Komponente. [V6]
- **3 Oberflächen:** human / agent-first (Playwright) / headless CI (`run verify`). [V6]
- **Aufzeichnen** als Beweisbündel (S3/teilen). [V6]

## G. Managed-Agents-Architektur
- **3 Ressourcen:** Agent (Gehirn) / Environment (Hände) / Session (Bindung, Events). [V1]
- **Hände vom Gehirn trennen** → Durability, Security, −90 % TTFT. [V1]
- **Events statt Tokens**, Session-States, Webhooks. [V1]
- **Out-of-the-box:** Sub-Agents, Memory/Dreaming, Outcomes, Vaults, MCP-Tunnels, Console Builder. [V1]
- **Bring your own compute/container** möglich. [V1]

---
---

# Teil III — Cheat-Sheets & Frameworks

## Entscheidung: Tool / Skill / Subagent
| Frage | Wenn JA → |
|---|---|
| Brauche ich eine konkrete Aktion/Integration? | **Tool** (erst Primitive, dann Custom, dann MCP) |
| Wird Info nur *manchmal* gebraucht? | **Skill** (Progressive Disclosure) |
| Will ich Arbeit parallelisieren / „viel Claude"? | **Subagent** |
| Brauche ich einen unvoreingenommenen zweiten Blick (Review)? | **Subagent** |
| Reicht stärkeres Modell statt mehr Struktur? | **Modell-Hebel** (z. B. Opus 4.7) |

## Tool-Reihenfolge (immer von oben)
1. Claude-Code-Primitives (bash/FS/websearch/to-do) → 2. Custom Local Tool → 3. MCP (geteilt/governt) → 4. Code statt MCP.

## Eval-Grader-Wahl
| Messung | Grader |
|---|---|
| Zählbar/strikt (Count, Regex, Tool-Call) | **Code** (deterministisch) |
| Qualität/Nuance/„taste" | **Judge** (Rubric 0–5, Gründe→Score) |
| „A oder B besser?" | **Pairwise** |
| Mehr Determinismus nötig | **Multi-Judge-Consensus** |
| Goldstandard, selten | **Human** |

## Claude-Code-Settings (Befehls-Cheat-Sheet)
| Befehl/Setting | Zweck | Empfehlung |
|---|---|---|
| `/effort` | Reasoning-Tiefe | **`xhigh`** (default), `max` bei Bedarf |
| `/fast` (Fast Mode) | schnellere Iteration (teurer) | für Spec-Iteration |
| Auto Mode (Shift+Tab) | autonomer Lauf | **immer an** |
| `/goal` | Ziel setzen | für längere Tasks |
| Modellwahl | Opus 4.7 = besseres Vision | Frontend/Screens: Opus, nicht Sonnet |
| Screenshots geben | Frontend-Feedback | regelmäßig |
| `ask_user_question` | Claude interviewt dich | für Spec-Erstellung |

## Universal-Workflow „Agent bauen" (Synthese)
1. **Spec** per Interview (`ask_user_question`) → als **HTML**.
2. **Architektur:** Start mit Primitives, System-Prompt kurz, Situatives in **Skills**.
3. **Tools:** Primitive → Custom → MCP (nur wenn nötig).
4. **Subagents** nur für Parallelisierung/Review.
5. **Evals** definieren (Code+Judge), **Baseline**.
6. **Hill Climbing:** iterieren, Claude triagieren lassen.
7. **Verifikation agent-nativ** ins Artefakt (DOM-State, Schemas/Fixtures/Invarianten/Probes), aufzeichnen.
8. **Memory/Dreaming** für Lernen über Zeit.
9. **Deploy** auf Managed Agents, wenn Hosting/Scaling/Security stören soll.

---
---

# Teil IV — Glossar
- **CMA / Managed Agents** — Anthropic-Plattform, die den Agenten-Harness (Loop, Sandbox, Scaling, Observability) übernimmt.
- **Harness** — die Infrastruktur um das Modell (Agent-Loop, Context-Mgmt, Compaction, Caching).
- **Agent / Environment / Session** — Gehirn / Hände / Bindung+Event-Stream.
- **Event** — geloggte Einheit (User-Msg, Tool-Call, Antwort) statt Token-in/out.
- **Skill** — bei-Bedarf in den Kontext geladenes Wissenspaket (Progressive Disclosure).
- **Subagent / Callable Agent** — separater Agent mit eigenem Kontext; CMA-managed = Callable Agent.
- **MCP** — Model Context Protocol; standardisierte Tool-Server (sparsam einsetzen).
- **Hill Climbing** — iteratives Eval-getriebenes Verbessern (Baseline → Änderung → Messung).
- **Grader** — Bewertungslogik: Code / Judge (LLM) / Human.
- **Saturation** — Eval liefert keine actionable Info mehr.
- **Memory Store** — persistenter Filesystem-Store über Sessions.
- **Dreaming** — async Multi-Agent-Job, der Memory anreichert/aufräumt (non-destruktiv).
- **Outcomes** — Rubric-basierte Zieldefinition für Agenten.
- **Vaults** — verschlüsselter Credential-Store (pro User/Session).
- **Bitter Lesson** — (Sutton) Daten/Compute schlagen handcodierte Constraints; → Modelle weniger einschränken.
- **Progressive Disclosure** — Info erst zeigen, wenn gebraucht.
- **Probe** — Test, der bewusst vom Happy Path wegdrückt.
- **TTFT** — Time-to-First-Token (Latenzmetrik).

---
---

# Teil V — Ergänzungen / weitere Infos
> Zusätzliche Repos als **Kontext** (nicht installiert) — „was man damit machen kann". Eingeordnet in die Themen A–G aus Teil II.

## Quelle R1 — ECC (Enhanced Claude Code)
**Repo:** github.com/affaan-m/ECC · **Lizenz:** MIT · **Typ:** Plugin-System / Framework für Claude Code (+ Cursor, OpenCode, Codex, Copilot)

**Was es ist:** Eine große Sammlung produktionsfertiger Bausteine, die Claude Code von „Editor-Erweiterung" zu einer **Multi-Agent-Orchestrierungs-Plattform** mit Gedächtnis, Security-Enforcement und Domänen-Expertise ausbaut. (Marketing-Zahlen im README mit Vorsicht genießen; relevant sind die Bausteine.)

**5 Bausteine (zeigt, wie ein reifes Claude-Code-Setup aussieht):**
- **Agents** (~60) — Spezial-Subagenten: `code-reviewer`, `security-reviewer`, `typescript-reviewer`, `python-reviewer` …
- **Skills** (~232) — Workflow-Definitionen nach Domäne (backend/frontend-patterns, TDD-workflow, security-review). Primäre User-Schnittstelle.
- **Commands** (~75) — Slash-Entrypoints: `/plan`, `/code-review`, `/build-fix`, `/security-scan`, `/tdd-workflow`, `/multi-plan`, `/multi-execute`, `/skill-create`, `/instinct-export`.
- **Rules** — „always apply"-Richtlinien (`rules/common/` + Sprachordner TS/Python/Go/Java…).
- **Hooks** (20+) — Event-Automationen via `hooks.json`: Auto-Format, `console.log`-Warnung, **Secrets blocken**, SessionStart lädt Kontext.

**Was man damit machen/lernen kann:**
- **Continuous Learning („Instinct", v2):** extrahiert Muster aus der Session-History → speichert High-Confidence-Muster als wiederverwendbare **Skills** → Team-Sharing (`/instinct-status`, `/instinct-import`, `/evolve`). → **Selbstverbessernder** Claude-Code-Workflow.
- **Verification-Loop-Skills** (build/test/lint/typecheck/security) — deckt sich mit der Verifikations-Idee aus V6.
- **Security:** AgentShield scannt CLAUDE.md/Hooks/MCP auf Injection-Risiken & Fehlkonfigurationen.
- **Cross-Harness:** eine Config für Claude Code / Cursor / Codex / OpenCode / Copilot.

**Einordnung:** belegt praktisch [C] (Tools/Skills/Subagents), [D] (Eval/Verification-Loops), [F] (Verifikation) und Claude-Code-Settings/Hooks. **Vorlage** dafür, wie man eigene Skills/Agents/Hooks/Commands strukturiert.

---

## Quelle R2 — Andrej Karpathy Skills
**Repo:** github.com/multica-ai/andrej-karpathy-skills · **Typ:** `CLAUDE.md` mit 4 Coding-Prinzipien (als Claude-Code-Plugin oder pro Projekt)

**Was es ist:** Coding-Leitplanken, abgeleitet aus Karpathys Beobachtungen typischer LLM-Fehler (falsche Annahmen ohne Rückfrage, Überkomplexität, Ändern von unrelated Code).

**Die 4 Prinzipien:**
1. **Think Before Coding** — Annahmen explizit machen, Mehrdeutigkeiten aufdecken, keine stillen Interpretationen.
2. **Simplicity First** — minimal nötiger Code, keine spekulativen Features/Abstraktionen.
3. **Surgical Changes** — nur ändern was nötig ist, Stil bewahren, kein ungefragtes Aufräumen.
4. **Goal-Driven Execution** — imperative Tasks in **verifizierbare Erfolgskriterien** + Verifikations-Loop umwandeln → eigenständiges Iterieren.

**Was man damit machen kann:** als `CLAUDE.md` global/pro Projekt einsetzen; in Cursor als Project Rules; mit eigenen Regeln mergen. Wirkt v. a. bei nicht-trivialen Tasks.

**Einordnung — starke Deckung mit den Talks:**
- „Think Before Coding" ≈ **[A] Claude interviewen lassen / nicht überspezifizieren** (V6, Bitter Lesson).
- „Goal-Driven + Verification" ≈ **[D]/[F]** Verifikations-Loop + `/goal` (V6).
- „Simplicity/Surgical" ≈ **[B]/[C]** schlanker Kontext, minimale Architektur (V2).
→ Quasi eine kompakte `CLAUDE.md`-Umsetzung der Best Practices aus Teil III.

---

## Quelle R3 — LLM Wiki ⭐ (direkt relevant fürs Bauen)
**Repo:** github.com/nashsu/llm_wiki · **Typ:** Cross-Platform-Desktop-App (Tauri/Rust + React) · setzt **Karpathys „LLM Wiki"-Methodik** um.

**Was es ist:** Verwandelt Dokumente in eine **automatisch organisierte, vernetzte Wissensbasis**. Statt klassischem RAG (jede Frage neu beantworten) wird **inkrementell ein persistentes Wiki aufgebaut und gepflegt** — genau die Art Wissensbasis, die wir hier gerade per Hand bauen.

**3-Schichten-Struktur:** Raw Sources (immutable) → Wiki (LLM-generiert, mit Cross-References) → Schema (Regeln/Config). Wiki enthält `purpose.md`, `schema.md`, `index.md`, `log.md` + kategorisierte Seiten (Entities/Concepts/Sources/Synthesis); **Obsidian-kompatibel** (`.obsidian/`).

**Kernfähigkeiten:**
- **Ingest-Pipeline (2-stufig):** Analyse (Entity/Concept-Extraktion, Widerspruchs-Erkennung) → Generierung (Wiki-Seiten mit Quellen-Traceability). Multi-Format (PDF/DOCX/PPTX/XLSX/Bilder/Web-Clips), SHA256-Caching, Ordner-Watch.
- **Knowledge Graph:** 4-Signal-Relevanz (Links, Source-Overlap, Adamic-Adar, Type-Affinity), Louvain-Community-Detection, „Graph Insights" (überraschende Verbindungen & Wissenslücken), interaktive Visualisierung.
- **Suche:** Keyword (EN word-split, CJK-Bigram) + optional Vektor-Semantik (LanceDB) + Graph-Expansion; Kontextfenster 4K–1M.
- **Deep Research:** Web-Suche (Tavily/SerpApi/SearXNG) → Synthese in Wiki-Seiten.
- **Human-in-the-Loop:** Review-Queue (Create Page / Deep Research / Skip).
- **Agent-Integration:** lokale HTTP-API (Port 19828, Token-Auth) + **MCP-Server** + fertiger **Agent-Skill für Claude Code/Codex** (Tools: Hybrid-Suche, File-Read, Graph-Traversal, Source-Rescan).
- **LLM-Provider:** OpenAI, **Anthropic**, Google, Ollama, custom.

**Was man damit machen kann:** Forschungs-/Lern-Wissensbasen aus Papern & Material; wartungsfreie, mitwachsende Doku; **agent-abfragbare** externe Wissensbasis (für RAG-/knowledge-aware-Agenten) via MCP.

**Einordnung & Bezug zum Projekt:**
- **[E] Memory & Dreaming:** llm_wiki ist die *lokale/offene* Entsprechung — persistente, deduplizierte, vernetzte Wissens-Schicht (Dreaming-artiges Anreichern + Index).
- **Direkter Bau-Pfad:** Unsere Transkripte (`*.txt`) + dieses Master-Dokument könnten als **Raw Sources** in ein llm_wiki fließen → auto-vernetzte Wissensbasis → per **MCP/Agent-Skill** aus Claude Code abfragbar.

---

## Querverbindungen der 3 Repos
- **R1 (ECC)** = „so strukturiert man ein reifes Claude-Code-Setup" (Skills/Agents/Hooks/Commands/Rules + self-improving Instinct).
- **R2 (Karpathy Skills)** = „so verhält sich Claude richtig" (4 Prinzipien als `CLAUDE.md`) — deckt sich mit Teil III.
- **R3 (llm_wiki)** = „so baut man die Wissensbasis selbst" (Karpathy-Methodik, MCP-abfragbar).
- Gemeinsamer Faden mit den Talks: **menschenähnliche Primitives, Skills/Progressive Disclosure, Verifikation-Loops, Memory/Wiki als persistente Schicht, agent-first.**

---

### Offene Fragen / zu klären
- Was genau wird gebaut? (eigener Skill/Agent · interner Leitfaden · llm_wiki-Wissensbasis · Prompt-/Template-System)
- Sollen die Transkripte in ein llm_wiki/Obsidian-Vault überführt werden?

### Bau-Ideen (was später daraus entsteht)
- **Eigenes Claude-Code-Skill-Set** nach ECC-Vorbild (R1) + Karpathy-`CLAUDE.md` (R2), getrieben von den Talk-Best-Practices.
- **llm_wiki-Wissensbasis** (R3) aus diesen Transkripten → MCP-abfragbar aus Claude Code.
- **Eval-Harness** für eigene Agenten (Teil II-D) mit Hill-Climbing-Loop.

---

## Ergänzung E1 — Tiefenextraktion der Transkripte (2026-06-10)
> Zweiter, gründlicherer Durchgang durch alle 6 Transkripte (Wort für Wort). Hier steht NUR, was in
> Teil I–IV fehlt oder dort weniger präzise ist. Status: Die Bau-Idee „Prompt-/Template-System" ist
> als **`Prompt_Master`** umgesetzt; diese Erkenntnisse sind dort in `references/` eingearbeitet.

### E1.1 Wörtliche Prompt-Patterns (Originalton — direkt kopierbar)
1. **QA-Loop** (V4 ~29:04): *„Required QA loop. Assume there are problems — your job is to find
   them. Approach QA as a bug hunt, not a confirmation step."* Plus Ausführungsteil (~29:36):
   *„Convert it to images, inspect every slide image yourself, fix the issues, re-render,
   re-inspect — do not stop until you've completed at least one fix-and-verify cycle."*
2. **Judge-Reihenfolge** (V4 ~35:38): Erst *„give me reasons why it should be high, give me reasons
   why it should be bad"* — **dann** *„based on all of those reasons together, make a final
   decision."* (Zuerst genannte Zahl wird sonst nur noch verteidigt — autoregressiv.)
3. **Judge-Rubric-Stil** (V4 ~19:04): pro Kriterium 1–2 Sätze Fokus-Beschreibung, z. B. *„the title
   should be simple and clear to indicate the main points; for main content avoid too much text and
   keep words concise; use a consistent and readable font size, style and color."* Dimensionen
   getrennt: Text · Image · Layout · Color · Coherence, je 0–5.
4. **Kalibrierungs-Anker** (V4 ~34:42): *„This is a bad example — say a zero: everything is just
   awful. These are some telltale signs that you are dealing with an extremely badly formatted
   slide deck."* (Anker für 0 UND 5 geben.)
5. **Slide-System-Prompt-Bausteine** (V4 ~22:05): Typo-Größen je Ebene (slide title / section
   header / body / caption); *„keep the body text concise, leave breathing room, left-align
   paragraphs"*; *„never use thin accent lines in the titles, don't pepper slides with emojis as
   decorative icons"* (Anti-„AI-tells").
6. **Interview-Trigger** (V6 ~15:00, Phase-1-Prompt des Workshop-Repos): *„I'm writing a bill
   splitting app. **Interrogate me** on the requirements so that I don't miss any in my upfront
   description."* → löst `ask_user_question`-Interview aus.
7. **Design-Richtungen** (V6 ~11:13): *„Give me four different design directions, explore them,
   generate them as HTML, and let me explore them across each other."* (Brutalist · Tokyo · Fintech · …)
8. **Eval-Triage** (V2 ~20:36): *„Look at my agent.py [Haupt-Loop] … do you have any thoughts on
   the system prompt? Maybe I can use skills instead of a long-running system prompt for
   progressive disclosure."* — Claude die Fehlklassen clustern lassen statt selbst wühlen.
9. **Memory-Schreibprinzip** (V5 ~21:02): *„It's good to write additional details down that a
   future agent might remember — dreaming can always go back and remove stuff that is no longer
   needed."* → beim Schreiben großzügig, beim Aufräumen systematisch.
10. **Dream-Zusatzinstruktionen** (V5 ~16:21): Dreaming nimmt eigene Instructions an — z. B.
    *„make sure you backfill these details"* oder *„I want this specific structure in my memory
    store"*; üblich 10–20 Sessions pro Lauf (bis ~100).

### E1.2 Warnungen & Fallstricke (konkret belegt)
- **Judges überwachen** (V4): Judge gab 2.8–4/5 für ein offensichtlich schlechtes Deck und **5/5
  für ein Bild, das gar nicht existierte**; Code-Grader meldete **20 Emojis, die visuell niemand
  sah** (steckten in Notizen/Metadaten). → Grader messen, was sie messen — nicht, was du meinst.
  Human-Spot-Checks der Judge-Urteile einplanen; „Saturation" erkennen.
- **Root-Cause-Klassen der Eval-Fails** (V2 ~19:01): (a) Modell übernimmt Arbeit, für die ihm ein
  Tool fehlt · (b) Output-**Struktur** nicht durchgesetzt (bes. Subagent→Orchestrator) ·
  (c) **Policy-Konflikte** im langen System-Prompt. → Erst Klasse bestimmen, dann fixen.
- **Baseline war real 62 %** (7/12), nicht 83 % (V2 ~18:07) — Messung schlug Bauchgefühl.
- **„Context anxiety"** (V1 ~4:56): Sonnet 4.5 brach Tasks zu früh ab → Harness-Workaround → mit
  Opus 4.5 Verhalten weg, Workaround obsolet. Lehre: **Workarounds für Modell-Marotten als
  „temporär" markieren** und bei Modellwechsel löschen (Bitter Lesson für Harnesses).

### E1.3 Neue Fakten/Zahlen (präziser als Teil I)
- V1: Bring-your-own-compute/-Container zu CMA; **Networking-Allowlist** pro Environment;
  **MCP-Tunnels** für private MCP-Server; Session-Löschung entfernt Daten aus allen Logs.
- V1 **Outcomes** wörtlich (~34:30): Rubric des gewünschten Ergebnisses definieren — *„it'll figure
  out along the way which tool calls it needs to execute towards that final result."*
- V5: Memory-Files **versioniert** (eigene Endpoints); Dream-Dauer **Minuten bis Stunden**;
  ~95 % Cache-Hit; ~50 % Batch-Discount geplant; Output-Store ersetzt Input-Store erst nach Review
  („retire" alter Stores).
- V5 **Index-Datei**: Slugs + Beschreibung je Memory-File — Ziel: Zukunfts-Agent liest Index
  statt **wide-grep** über alles.
- V6: Cloud-Code-Team zeichnet **faktisch alle Frontend-Änderungen** als Verifikations-Clips auf
  (S3, „Beweisbündel"); HTML-Spec ist langfristig **token-effizienter** (weniger Iterationen trotz
  teurerer Einmal-Generierung); `data-verify`-Attribute (z. B. `total/done/active`) machen
  Verifikation **unabhängig vom App-State**; Befehle `run verify` / `bun verify`.
- V2: Endstand 92 % · 12→**3 Tools** (bash/read/write) · System-Prompt 400→50→**15 Zeilen** ·
  >200k Tokens/Task → drastisch runter. Effort-Gewohnheit des Speakers: Opus 4.7 + xhigh,
  „set and forget".
- V3: Sieger **20 Diamanten**; Metrik Diamanten÷Tokens (Effizienz schlägt rohe Power).

### E1.4 Mapping: CMA-Konzepte → lokales Claude Code (so nutzen wir es)
| CMA-Konzept (Talks) | Lokale Entsprechung |
|---|---|
| Memory Store (Filesystem, grep/bash) | `vault/`-Ordner im Projekt |
| Dreaming (async, non-destruktiv, Index) | `/dream`-Command (Plan zeigen → anwenden → Index neu) |
| Outcomes (Rubric statt Tool-Calls) | PLAN-Gates als prüfbare Erfolgskriterien |
| Callable Agents (Observability, saubere Kommunikation) | `.claude/agents/` + **Rückgabe-Vertrag** (Geändert/Verifiziert/Annahmen/Offenes) |
| Session-Events/Logs | `vault/log.md` + Git-History (Commit je Gate) |
| Vaults (Credentials) | `permissions.deny` auf `.env*`/Secrets + OS-Keyring |

---

## Ergänzung E2 — Verifizierte Claude-Code-Mechanik (Stand Juni 2026)
> Gegen die offizielle Doku geprüft. Operativ ausformuliert (Syntax, Beispiele) in
> `Prompt_Master/references/power-features.md` — hier nur die Merkliste.
- **Hooks** (`settings.json`): Events u. a. PreToolUse/PostToolUse/UserPromptSubmit/SessionStart/
  Stop/SubagentStop/PreCompact; Matcher als Regex (`"Edit|Write"`); **Exit-Code 2 blockt** (stderr →
  Claude); stdout von SessionStart/UserPromptSubmit landet im Kontext. → deterministische Automation.
- **Commands** (`.claude/commands/*.md`): Frontmatter (`description`, `argument-hint`,
  `allowed-tools`, `model`, `effort`, `context: fork`); `$ARGUMENTS`/`$1`; `` !`befehl` `` wird vor
  dem Prompt ausgeführt; `@datei` bettet Inhalte ein.
- **Agent-Frontmatter**: zusätzlich zu `model`/`effort`/`tools`: `maxTurns`, `skills` (vorladen),
  `memory` (user/project/local), `background: true`, **`isolation: worktree`**, `permissionMode`.
- **Permissions**: `allow`/`deny`/`ask` mit Patterns wie `Bash(npm run test*)`, `Read(.env*)`;
  Built-in **`/fewer-permission-prompts`** generiert Allowlist aus echten Sessions.
- **CLAUDE.md**: `@imports` (max. 4 Ebenen, sparsam); `CLAUDE.local.md` (persönlich, gitignored);
  **nested CLAUDE.md** in Unterordnern lädt on-demand (Monorepo-Pattern); `/memory`, `/init`.
- **Sessions**: Checkpoints **Esc Esc** / `/rewind` (Code+Konversation zurück); `--continue`/
  `--resume`; `/context` zeigt Verbrauch; `/compact <fokus>`.
- **Headless/CI**: `claude -p "…"` mit `--output-format json|stream-json`, `--allowedTools`,
  `--permission-mode`, `--max-turns` → Gates nachts in CI; GitHub-App für `@claude`-PR-Reviews.
- **Parallel**: `claude --worktree` (Session in eigenem Git-Worktree, Auto-Cleanup); `Ctrl+B`
  backgrounded laufende Tasks.
- **Denken/Modi**: Wort **`ultrathink`** = Max-Denken für einen Schritt; `/model opusplan` = Opus
  plant + Sonnet baut (eingebautes Zwei-Modell-Routing); `/fast` (Opus, teurer/schneller) für
  Spec-/Design-Iteration; `/goal <ziel>` persistentes Ziel; Auto Mode via Shift+Tab.
- **MCP**: Projekt-Config `.mcp.json` (ins Git); **Playwright MCP** (`npx -y @playwright/mcp@latest`)
  = der eine MCP, der sich bei UI-Projekten fast immer lohnt (agent-native Verifikation).
- **Built-ins statt Eigenbau**: `/code-review` (low–ultra) · `/security-review` · `/simplify` ·
  `/verify` · `/run` · `/deep-research` · `/loop` · `/schedule` · `/review` · `/init`.
- **Plugins**: Commands+Agents+Skills+Hooks+MCP als installierbares, teilbares Paket (`/plugin`) —
  Endausbau-Pfad für den Prompt Master.

---

## Ergänzung E3 — Offizielle Anthropic-Best-Practices für Tool-/Skill-Bau (06/2026)
> Aus zwei offiziellen Leitfäden geprüft. Operativ ausformuliert in
> `Prompt_Master/references/tool-skill-authoring.md`. Hier die Merksätze.
> Quellen: [Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
> · [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
> · [Equipping agents with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills).

### E3.1 Skills (SKILL.md)
- **Claude kennt das Format nativ** — kein „Skill-zum-Skill-Bauen" nötig; „bau mir einen Skill für X"
  reicht. (Es gibt zusätzlich ein offizielles `skill-creator`-Skill für interaktiven Bau.)
- **Empfohlener Bau-Loop: Claude A baut, Claude B testet** — A destilliert aus einer real gelösten
  Aufgabe, ein frischer B nutzt den Skill, Lücken zurück an A. = Hill-Climbing auf Skills.
- **Eval ZUERST:** „Create evaluations BEFORE writing extensive documentation." 3 Szenarien, Baseline
  ohne Skill, minimal schreiben, iterieren.
- **`description` = Auslöser:** dritte Person (wird in System-Prompt injiziert!), Was **und** Wann,
  konkrete Stichwörter; Claude **untertriggert** → ruhig „pushy" formulieren. Limits: `name` ≤64
  (`a-z0-9-`, kein `claude`/`anthropic`), `description` ≤1024. Name in **Gerund-Form**.
- **Knapp:** Body **< 500 Zeilen**; „context window is a public good"; nichts erklären, was Claude
  weiß. Referenzen **1 Ebene tief**, Domänen-Split spart Kontext, Skripte werden **ausgeführt**
  (0 Token), nur Output zählt. **Vorwärtsslashes** (auch Windows).
- **Freiheitsgrade an Fragilität:** schmale Brücke (Geld/Migration → exakter Befehl) vs. offenes Feld
  (Review → Richtung geben). Skripte: **lösen statt abschieben**, keine Voodoo-Konstanten,
  Plan→Validate→Execute bei Batch/riskant. **Mit allen Zielmodellen testen** (Haiku braucht mehr Detail).

### E3.2 Tools (API/MCP-Design)
- **Konsolidieren statt Endpunkte spiegeln** (`schedule_event` statt list+create); **suchen statt
  auflisten**; eindeutige Param-Namen (`user_id`), `strict: true`-Schema.
- **Sinnvolle Rückgaben:** sprechende statt UUID-IDs, `response_format`-Enum (concise/detailed),
  Pagination/Filter mit Defaults; **Fehlermeldungen handlungsleitend** (kein Traceback);
  **Namespacing** (`asana_search`).
- **Eval-getriebene Tool-Iteration:** Prototyp → Eval-Tasks aus echten Workflows → programmatisch
  messen (Accuracy/Tokens/Errors) → Transkripte mit Claude analysieren → Tools refactoren.

### E3.3 Standardisierung (Kontext)
- **Agent Skills sind seit 18.12.2025 offener Standard** — von OpenAI (Codex/ChatGPT), Google
  (Gemini CLI), GitHub Copilot, Cursor übernommen. SKILL.md-Wissen ist also **cross-harness** nutzbar,
  nicht Claude-only.
