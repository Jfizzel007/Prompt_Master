# Code with Claude (London) — Best Practices für Claude Code & Agenten

Quelle: 6 Workshop-Talks des **Applied-AI-Teams von Anthropic**. Transkripte per Groq Whisper erstellt (englisch), Modellnamen wie im Original (Opus 4.7, Sonnet 4.6/4.5). Hinweis: Whisper schreibt teils „Cloud"/„Qlod" statt „Claude" und „CMA" = Cloud/Claude Managed Agents.

---

## Video 1 — Ship your first Managed Agent (Isabella He)

**Kernthema:** Claude Managed Agents (CMA) — die schnellste Art, produktionsreife Agenten zu bauen.

**Entwicklungsstufen der Anthropic-Plattform:**
1. **Messages API (2023):** roher Modellzugriff, du baust alle Primitives selbst (Agent-Loop, Context-Management, Compaction).
2. **Agent SDK:** Harness, um Claude Code programmatisch aufzurufen — aber Hosting/Scaling/Sicherheit liegt bei dir.
3. **Managed Agents (CMA):** Anthropic übernimmt Harness, Sandboxing, Observability, Tool-Runtime, Scaling. Du kümmerst dich nur noch um Task + Agent-Konfiguration. → 10–15× schneller in Produktion.

**Warum managed?** Harnesses müssen mit den Modellen mitwachsen. Beispiel: Sonnet 4.5 hatte „context anxiety" (brach Tasks zu früh ab) → man baute Gegenmaßnahmen in den Harness → mit Opus 4.5 war das Verhalten weg → die Harness-Arbeit war obsolet. CMA nimmt dir diese Pflege ab.

**3 Kern-Ressourcen:**
- **Agent** = Persona + Fähigkeiten (System-Prompt, Modell, MCP-Server, Skills). Das „Gehirn".
- **Environment** = Container, in dem der Agent handelt. Die „Hände".
- **Session** = verbindet Agent + Environment, streamt Events an den User.

**Wichtige Design-Entscheidung — Hände vom Gehirn trennen (decoupling):**
- Agent-Loop läuft **serverseitig** → Laptop zuklappen / hart neuladen → alles bleibt erhalten (Durability).
- Sicherheit: Credentials werden vom Sandbox entkoppelt, verschlüsselt (siehe Vaults).
- Latenz: >90 % Reduktion bei Time-to-First-Token (P95), weil nicht für jede Session ein Container hochgefahren werden muss.

**Sessions sprechen in Events, nicht Tokens-in/Tokens-out:** Jedes Event (User-Message, Tool-Call, Agent-Antwort) wird geloggt → Observability + einfaches Resume. Session-States: idle → running → rescheduling → terminated. Per **Webhook** kann ein externes Ereignis eine Session resumen/starten.

**Praxis-Tipps für echte Agenten (SRE-Beispiel):**
- So viel Kontext/Daten wie möglich geben → Context Engineering ist der Haupthebel.
- **Runbook-Skill:** dem Agenten dieselben Materialien geben wie einem menschlichen Entwickler (Runbooks, Postmortems).
- Lokale Tools (z. B. `get_metrics` aus JSON) lassen sich später 1:1 gegen Produktionssysteme (Datadog) tauschen — gleiches Wire-Protokoll.

**Beyond the basics:** Sub-Agents, Memory + **Dreaming**, **Outcomes** (Rubric statt nur Tool-Calls), **Vaults** (verschlüsselte Credentials pro User/Session), Webhooks, MCP-Tunnels, Console Agent Builder.

---

## Video 2 — Tool, Skill, or Subagent? (Will) ⭐ zentral

**Kernthema:** Ein Agent, der über die Zeit zu komplex wurde (System-Prompt 400 Zeilen, 12 Tools, 3 Subagents) regrediert. Wie man ihn durch die richtigen Primitives wieder fit macht — per Eval-getriebenem „Hill Climbing".

**Das Problem (Beispiel-Agent „StockPilot", Inventar-Management):**
- System-Prompt zu lang & widersprüchlich → Modell verwirrt (z. B. nutzt Promo-Multiplikator 1.35 statt 3.1 — Halluzination durch Kontext-Konflikt, **kein** Modellproblem).
- Subagent ↔ Orchestrator: Kommunikationsbruch = häufigste Fehlerquelle.
- Eval-Score fiel auf 62–83 %.

**DIE ZENTRALE REGEL — mit menschenähnlichen Primitives anfangen:**
> Wenn du zur Arbeit kommst, hast du: einen Computer, ein Dateisystem, Browser/Websuche, die Fähigkeit Code zu schreiben & auszuführen. Genau diese Primitives gibt Claude Code dem Modell. Beim Agentenbau **immer zuerst diese Primitives**, dann erst Spezial-Tools.
- Foundational Tools: **Code-Ausführung (bash), Dateisystem-Navigation, To-Do-Liste, Websuche.**
- Diese erst geben, bei Bedarf entfernen, **dann** Custom-Tools ergänzen.
- Vorteil: Bei neuen Modellen einfach das bessere Claude „reinstecken" — es nutzt dieselben Primitives besser.

**Code-Ausführung statt Daten in den Kontext laden:**
- Statt eine ganze CSV in den Kontext zu kippen → Claude ein bash/Python-Tool geben, das ein Script schreibt und nur das Ergebnis liest.
- Effekt im Talk: Token-Verbrauch von **>200.000 → drastisch runter**, Kosten + Laufzeit runter. (Mehr Turns sind okay, wenn Tokens/Kosten sinken.)

**Tool-Hierarchie (Reihenfolge der Wahl):**
1. **Claude-Code-Primitives** (web search, code execution, file system) — bei CMA standardmäßig enthalten.
2. **Custom Local Tools** — nur für diesen Agenten.
3. **MCP** — erst wenn mehrere Clients/Agenten denselben standardisierten, governten Tool-Satz brauchen. **Nicht** zu MCP rennen: chaotische, überlappende MCP-Server verschmutzen den Kontext.
4. **Code-Execution als Tool-Ersatz:** Claude CLIs/APIs per Code aufrufen lassen statt MCP → flexibler, weniger Kontext-Ballast.

**Skills — Progressive Disclosure:**
- Skill = verpackte, komponierbare Information, die Claude **nur bei Bedarf** in den Kontext zieht.
- System-Prompt **nur** für Infos, die Claude **immer** (task-unabhängig) braucht.
- Alles Situative (Policies, Prozeduren, Brand/UI-Komponenten, Testprozesse, Forecasting-Regeln) → in Skills.
- Im Talk: System-Prompt **400 → ~15–50 Zeilen**, Rest in Skills → weniger Kontext-Verschmutzung, mehr Flexibilität, Eval-Score **→ 92 %**.

**Subagents — nur in 2 Fällen:**
1. **Viel Claude auf ein Problem werfen** (Parallelisierung): Deep Research, Websuche, Codebase-Exploration.
2. **Frischer Blick / Trennung:** wer Code schreibt, soll ihn nicht selbst reviewen → separater Code-Review-Subagent ohne Kontext des Autors. Ebenso Forecasting getrennt halten, damit der Haupt-Kontext es nicht verzerrt.
- Bei CMA: **Callable Agents** (managed subagents) statt Subagent-als-Tool → saubere Observability/Logging + bessere Orchestrator-Kommunikation.
- Da Frontier-Modelle stärker werden: oft Subagents ganz streichen und Fähigkeit in den Haupt-Orchestrator ziehen.

**Hill Climbing auf Evals (Kern-Workflow von Anthropic):**
1. Baseline messen → 2. Architektur ändern (Tools/Skills/Subagents) → 3. Evals erneut laufen → 4. iterativ verbessern.
- Claude Code selbst zum **Triagieren** der Eval-Fehler nutzen (Themen/Root-Causes finden lassen).
- Evals mitwachsen lassen, wenn die Produktfähigkeiten wachsen.

**Eval-Setup im Talk:** 12 Tasks, 5 Grader-Typen; „R" = Regression (single-turn), „F" = Failure mode (multi-turn). Deterministische Grader (Turn-Count, Latenz, Tokens) + LLM-as-Judge (Ton, Stil, Qualität).

**Will's Endarchitektur:** Orchestrator auf CMA, 3 Tools (bash/read/write), System-Prompt 15 Zeilen, Business-Logik in Skills, 1 Forecasting-Subagent behalten.

---

## Video 3 — Agent Battle: Mine the most diamonds (Ben & Jeff)

**Format:** Live-Wettbewerb — Agent mined Diamanten in Minecraft (Mind Flayer Bot, MCP-Tools wie MineBlock/Jump/GoNearThings, keine Visuals). Demonstriert CMA-Deploy + Hill Climbing spielerisch.

**Lernziele/Takeaways:**
- Managed Agent bauen & deployen; alle starten mit gleichem Seed/Starter-Kit.
- **Einfluss der Agent-Konfiguration** spüren: System-Prompt, Modell-String, Skills, MCPs.
- Bewertung = **Diamanten-zu-Token-Verhältnis** (nicht nur Maximum) → zwingt zu effizientem System-Prompt statt „schwerstes Modell reinwerfen".
- Hill Climbing: 5-Min-Runs + ~1-Min-Eval-Set zum schnellen Iterieren; Run jederzeit mit Ctrl-C killbar.
- `myagent.py`: Modell, (anfangs leerer) System-Prompt, Skill (mitgeliefert oder eigener), MCP-Server — das sind die Stellhebel.
- Mitgelieferter **Cloud-Code-Skill** hilft beim Setup.
- Gewinner: 19–20 Diamanten. Effizienz schlägt rohe Power.

---

## Video 4 — Evals for taste: Hill-climbing a slide-generation agent

**Kernthema:** Evals selbst bauen — besonders für **subjektive Qualität („taste")**. Beispiel: Slide-Generierungs-Agent.

**Warum eigene Evals:**
- Öffentliche Benchmarks (SWE-bench, Terminal-Bench, Tau-Bench, BrowseComp, OSWorld, ARC-AGI-2) messen generische Fähigkeiten — **nicht deinen** Use-Case.
- Ohne Evals: nur reaktiv, „flying blind", Bauchgefühl/„Vibes" sind nicht actionable, Regressionen unsichtbar.
- Mit Evals: definieren was Erfolg ist; neue Modelle schneller adoptieren; Probleme vor Launch sichtbar machen.

**3 Grader-Typen:**
1. **Code-Grader** (deterministisch): String/Regex/Fuzzy-Match, statische Checks, Tool-Call-Checks. Schnell, billig, deterministisch — aber spröde, wenig Nuance. (Bsp: Emoji zählen, Slide-Anzahl, Shapes/Clutter, Fontgröße.)
2. **Model-Grader (LLM-as-Judge):** Rubric-basiert, Score 0–5 (Bsp: „Ist das Slide hochwertig?", Farbkontrast, Layout). Flexibel, skalierbar, nuanciert — aber nicht-deterministisch, teurer, braucht Kalibrierung.
   - **Pairwise Comparison** (welches von zweien ist besser & warum) — unterschätzt, gut wenn „besser" schwer definierbar.
   - **Multi-Judge Consensus** (best-of-3, Mehrheit) — mehr Compute → mehr Determinismus.
3. **Human-Grader:** teuerste, langsamste, aber höchste Qualität. Für A/B-Tests & Spot-Checks.

**WICHTIGE Judge-Technik — Reihenfolge:** LLMs sind autoregressiv. Wenn der Judge **zuerst die Zahl** ausgibt, rationalisiert er sie danach (begründet jede „4" als 4). → **Erst Gründe/Pros/Cons sammeln, DANN Score.** Immer Begründungen verlangen.

**Hill-Climbing-Loop am Slide-Agent:**
1. Simpler Prompt → hässliche Slides (Emojis, Overlaps, Mini-Fonts).
2. Failure Modes per Grader finden → System-Prompt anreichern (Typografie-Größen, Layout/Dichte, „avoid AI-generated tells: keine Deko-Emojis, keine dünnen Akzentlinien").
3. Neue Anforderung (Diagramme) → wieder Prompt updaten → neu bewerten.
4. **QA-Loop** (transversal nützlich): Creator-Agent ↔ Kritiker-Agent. Prompt: „Assume there are problems, your job is to find them. Approach QA as a bug hunt, not a confirmation step." Nicht stoppen bis ≥1 fix-and-verify-Zyklus. Bei Slides: zu Bildern rendern, jedes Slide selbst inspizieren, fixen, neu rendern.
5. **Oder einfach stärkeres Modell:** Wechsel Sonnet → Opus 4.7 mit simplem Prompt → sofort besser (keine Emojis, lesbare Fonts) — das Modell „weiß" was ein gutes Slide ist.

**Evals sind ein lebendes Artefakt:** Nicht einmalig. „Saturation" = Eval liefert keine actionable Info mehr. Kalibrierung von Judges ist fragil → echte Zeit investieren. Wenn der Judge zu hohe Scores gibt (4–5 für schlechte Slides) oder eine 5 für ein nicht vorhandenes Bild → der Grader misst das Falsche → Grader nachschärfen (Ankerbeispiele für „0 = awful" geben).

---

## Video 5 — Agents that remember (Kevin)

**Kernthema:** Agenten Gedächtnis über Sessions geben — **Memory Stores** + **Dreaming**.

**Problem:** Sessions sind isoliert — kein Transfer von Wissen zwischen ihnen.

**Memory Store:**
- Persistenter, **dateisystem-artiger** Store, als Resource an Sessions gemountet; Modell hat Read/Write-Tools.
- Bewusst als Filesystem, weil mächtig: `bash` zum Erkunden, `grep` für Keywords, Dateien lesen.
- Beliebig viele Stores (pro User/Workspace/Org — du definierst die Grenzen).
- Parameter beim Mounten: **`prompt`** (steuert, was erinnert/geschrieben wird) und **`access`** (`read_write` default oder `read_only`).
- Memory-Files sind **versioniert**; per CLI/Console auflist-, editier- und manuell befüllbar.
- Demo: Session 1 schreibt Infos in `sessions.md`; spätere Session nutzt `grep` und findet sie wieder.

**Dreaming:**
- **Asynchroner Batch-Job** (API/Console), der über einen Input-Memory-Store + eine Menge Session-Transkripte läuft.
- **Multi-Agent-Harness:** Orchestrator spawnt **1 Subagent pro Input-Session** → bewusst **exhaustive by design** (bei 100 Transkripten alles prüfen, nichts übersehen).
- Tut: Fact-Checking, Anreichern (Daten, IDs, Details), Organisieren/Deduplizieren, Staleness-Check, **Index-Datei** mit Slugs für schnellen Zugriff.
- **Non-destruktiv:** klont Input- in einen **Output-Memory-Store**; Console zeigt einen **Diff**; Human-in-the-Loop-Review möglich.
- Modellwahl Opus 4.7 (Qualität) oder Sonnet 4.6 (günstiger). Tokens: bewusst hoch, aber **~95 % Cache-Hit-Rate**; Batch-Discount (~50 %) geplant.
- Mehr Details merken hilft Zukunfts-Sessions (man kann schwer vorhersagen, was später gebraucht wird); Dreaming entfernt später Unnötiges.

**3 komponierbare Schichten:** Session (isoliert, ephemer) → Memory Store (verbindet Sessions) → Dreaming (organisiert/anreichert/verbessert Memory über Zeit, hält sie beherrschbar).

---

## Video 6 — How we Claude Code (Arno) ⭐ zentral

**Basis:** Tarek's SF-Talk **„The Unreasonable Effectiveness of HTML Files"** (Blogpost). Wie das Team intern mit Claude Code arbeitet. 3 Ebenen: Prompten/Spec, Verstehen/Planen, Verifizieren.

**Leitgedanke — Bitter Lesson (Richard Sutton):** Je fähiger die Modelle, **desto weniger constrainen**. Akzeptiere: Claude ist oft besser darin, Anforderungen aus dir herauszuholen, als du darin, sie zu spezifizieren. Anforderungen sind in dir latent — lass Claude dich interviewen.

**1. Prompting / Spec-Erstellung:**
- **Schlechtes Prompting:** „make it better", „make no mistakes".
- **Gutes Prompting:** Domänen/Interessensbereiche nennen, Outcome **nicht** überspezifizieren, Zielgruppe/Audience benennen, offene Fragen zulassen.
- Claude explizit das **`ask_user_question`-Tool** nutzen lassen → es interviewt dich Schritt für Schritt und schreibt daraus die Spec. Je länger der Agent läuft, desto wichtiger eine vollständige Spec — vorab kriegst du nie alles, also iterativ mit Claude.

**2. Verstehen & Planen — HTML statt Markdown:**
- Markdown = „lingua franca" des AI-Dev-Lifecycle, aber zu lang/wenig dicht. Ab ~200 Zeilen liest sie keiner mehr (auch Kollegen nicht).
- **HTML-Files** sind informationsdichter & ergonomischer: anklickbar, Screenshots möglich, via **Playwright MCP** interaktiv. Front-Verlagerung der Verifikation, die sonst der Mensch in der Spec macht.
- Praxis: Claude (Opus 4.7) **mehrere Design-Richtungen als HTML** generieren lassen (z. B. Brutalist, Tokyo, Fintech), durchklicken, Feedback geben.
- Gegen „HTML ist token-ineffizient": langfristig **weniger Iterationen** durch reiche Spec, auch wenn die Einmal-Generierung mehr Tokens kostet.

**3. Verifikation agent-nativ machen (Kern):**
- Ziel: Verifikation **ins Artefakt selbst** einbetten, sodass der Agent sie selbst treiben kann (auch headless).
- Technik (React-Demo): Komponenten publizieren ihren **State in den DOM** (z. B. `data-verify`-Attribute, `total/done/active`) statt dass der Agent den DOM scrapen muss → Verifikation **unabhängig vom App-State** lauffähig.
- Pro Komponente: **Schemas, Fixtures (bekannte States), Invarianten** (die immer gelten müssen) + **Probes**, die bewusst vom Happy Path wegdrücken.
- **3 Oberflächen, gleiche Logik:** (a) human-readable Dashboard, (b) agent-first aus dem Browser (Playwright MCP), (c) headless/CI via `run verify` / `bun verify`.
- **Verifikation aufzeichnen:** Clips/Videos der Verifikationsschritte → auf S3 / mit Kollegen teilen = Beweisbündel. **Das Cloud-Code-Team zeichnet so faktisch alle (Frontend-)Änderungen auf**, bei aktueller Shipping-Geschwindigkeit.
- Vieles davon generiert **Claude für Claude** → skaliert, immer weniger menschliche Touchpoints. Das Neue ist das **Remixen bekannter Primitives**, damit sie **agent-first** nutzbar werden.

**Konkrete Claude-Code-Settings, die das Team empfiehlt:**
- **Auto Mode** (Shift+Tab cyclen) → „You need to be using Auto Mode."
- **`/effort` auf `xhigh`** (Default-Empfehlung), optional `max`. „Set xhigh with Opus 4.7 and forget about it."
- **Fast Mode** (`/fast`): teurer, aber super zum schnellen Iterieren an Specs.
- **`/goal`** zum Zielsetzen.
- **Modellwahl:** **Opus 4.7** wegen besserem **Vision-Modell** (Frontend, Screenshots) — **Sonnet hier nicht empfohlen**.
- **Screenshots** regelmäßig an Claude geben (besonders Frontend — Misalignments sind schwer in Worten zu beschreiben).
- Repo: `CWC Workshops` → „how we cloud code" (Phase 1 Interview-Prompt, Phase 2 vier HTML-Design-Richtungen, Phase 3 Verifikations-Framework).

---

## Querschnitt — Die wichtigsten Best Practices (Synthese)

1. **Mit menschenähnlichen Primitives starten:** bash/Code-Ausführung, Dateisystem, To-Do-Liste, Websuche. Spezial-Tools nur bei Bedarf ergänzen. (V2)
2. **Code-Ausführung > Daten in den Kontext:** Claude schreibt Scripts und liest Ergebnisse → massiv weniger Tokens/Kosten. (V2)
3. **Progressive Disclosure via Skills:** System-Prompt kurz halten (nur Immer-Wissen), alles Situative in Skills. (V2)
4. **Subagents sparsam:** nur für Parallelisierung oder „frischen Blick" (z. B. Review). Sonst in den Haupt-Agenten ziehen. (V2)
5. **Tool-Reihenfolge:** Claude-Code-Primitives → Custom Local Tools → MCP (erst bei geteiltem, governtem Bedarf) → ggf. Code statt MCP. (V2)
6. **Eval-getriebenes Hill Climbing:** Baseline → ändern → neu messen → iterieren. Claude Code zum Triagieren der Fehler nutzen. Evals mitwachsen lassen. (V2, V3, V4)
7. **Eigene Evals bauen** statt öffentlicher Benchmarks; deterministische + Judge- + (selten) Human-Grader mischen. Judge: erst Gründe, dann Score. (V4)
8. **QA-Loop** (Creator ↔ adversarieller Kritiker „bug hunt"): transversal nützlich. (V4)
9. **Modell-Hebel nicht vergessen:** Oft schlägt „stärkeres Modell + simpler Prompt" mühsames Prompt-Tuning. (V4)
10. **Claude interviewen lassen** (`ask_user_question`) statt vorab alles zu spezifizieren — die Modelle extrahieren Requirements besser. (V6, Bitter Lesson)
11. **Specs als HTML** (dicht, anklickbar, Screenshot/Playwright) statt langer Markdown. (V6)
12. **Verifikation agent-nativ ins Artefakt** (State im DOM, Schemas/Fixtures/Invarianten/Probes), 3 Oberflächen (human/agent/CI), Verifikation aufzeichnen. (V6)
13. **Claude-Code-Settings:** Auto Mode an, `/effort xhigh`, Fast Mode für Spec-Iteration, `/goal`, Opus 4.7 (Vision) für Frontend, Screenshots geben. (V6)
14. **Context Engineering ist der Haupthebel** — so viel relevanter Kontext wie möglich, aber Kontext nicht mit Unnötigem verschmutzen. (V1, V2)
15. **Für lange Tasks:** Verifikation nach vorn verlagern (sonst verbrennt ein lang laufender Agent viele Tokens am falschen Pfad). (V6)
16. **Memory + Dreaming** für sessionübergreifendes Lernen: Filesystem-Memory-Store + async, non-destruktives, exhaustives Dreaming (Index, Dedup, Fact-Check). (V5)
17. **Managed Agents** wenn Hosting/Scaling/Security stören soll → nur Agent-Design selbst bauen; Hände vom Gehirn trennen (Durability, Security, Latenz). (V1)

---

## Gespeicherte Dateien (in diesem Ordner)
- `01-ship-managed-agent.txt` … `06-how-we-claude-code.txt` — vollständige Transkripte mit Zeitstempeln
- `*.json` — Segmente als JSON (Start/End/Text) zum Weiterverarbeiten
- `_transcribe.py` — Helper (Audio laden + Groq-Whisper)
- `00-ZUSAMMENFASSUNG.md` — dieses Dokument
