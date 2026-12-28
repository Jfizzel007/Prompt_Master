# Meta-Vault — Index

> Katalog der Selbst-Lessons des Prompt Masters. **Künftige Läufe lesen diesen Index** (Slug +
> Einzeiler) statt den ganzen `lessons/`-Ordner zu durchsuchen. `/dream` hält ihn aktuell.

## Lessons nach Bereich (`area`)

- **intake**
  - [[technische-entscheidung-mit-beispiel-erklaeren]] — Trade-off-Entscheidungen mit Beispiel aus dem
    User-Material + Domänen-Analogie erklären, nicht abstrakt. **✅ eingebaut (2026-06-22)** — siehe unten.
  - [[geliefertes-briefing-gegen-ordner-abgleichen]] — Briefing-Referenzen früh gegen realen
    Ordnerinhalt abgleichen; fehlende Teile/Dubletten benennen, bevor die Spec steht.
  - [[agent-haertegrad-nach-zweck]] — Härtegrad nach Zweck wählen: kundengerichtet → hart (Treue);
    intern/explorativ → weich (Analyst + Code als Werkzeug); harte Einzel-Guardrails (Datenschutz) separat.
    *(3× bestätigt, zuletzt 2026-09-08 → „weicher Coach + zwei feste Regeln")*
  - [[wissens-vault-vor-pipeline]] — mechanik-lastiger User-Brief ist Ideensammlung, nicht Spec; Intake-Frage
    „was muss der Agent wissen, das er heute nicht weiß?" → Researcher mit Belegpflicht **vor** dem Scaffold,
    `vault/wissen/` mit Status je Aussage; fehlender Bestand → Interview als erster PLAN-Schritt.
- **scaffold**
  - [[mcp-abhaengigkeit-pro-projekt-verdrahten]] — Tool-/MCP-Abhängigkeit (z. B. PixelLab) pro Projekt
    in `.mcp.json` verdrahten + Verfügbarkeit prüfen; Token nur als `${ENV}`, gitignored.
    **✅ eingebaut (2026-06-18)** — siehe unten.
  - [[verify-und-run-helfer-fuer-engine-projekte]] — bei sichtbarem Output **zwei** Helfer scaffolden
    (`verify` headless + `run` GUI), beide allowlisten; Engine-`.exe` per Auto-Detection (kein PATH-Zwang).
  - [[gehirn-um-bestehende-pipeline-scaffold]] — „Gehirn um bestehenden Code" ist ein eigener Modus:
    PLAN = Inbetriebnahme+Rezept · domänen-Commands · Bestandscode via `permissions.deny` · Reproduktion als Gate.
    **✅ eingebaut (2026-06-22)** — siehe unten.
  - [[integritaets-gate-fuer-office-binaer-bestand]] — bei binärem/Office-Bestand (Excel/Word/PDF) statt
    Byte-Identität ein **Struktur-Integritäts-Gate gegen die Original-Baseline** bauen (Farben/Kommentare/
    Verknüpfungen + Platzhalter-Scan), Roundtrip vor der Doku beweisen. **✅ eingebaut (2026-06-23)** — siehe unten.
  - [[verwandte-faehigkeit-an-domaenengehirn-andocken]] — verwandte Ausgabe-Art (z. B. BPMN neben Checklisten)
    **ans bestehende Projekt andocken** (geteiltes `vault/`-Wissen + Guardrails) statt zweites Gehirn; eigenes
    deterministisches Struktur-Gate je Artefakt. Gate-Idee gilt auch für erzeugte XML/strukturierte Texte.
    **✅ eingebaut (2026-06-23)** — siehe unten.
  - [[darstellung-render-werkzeug-on-demand]] — schwere Render-/Darstellungs-Werkzeuge nicht vorab einbauen:
    Umgebung beim Scaffold prüfen + erzeugten Agenten befähigen, das Werkzeug bei Bedarf **selbst zu bauen**
    (mit Verify, Persistenz in `tools/`, mehrstufig).
  - [[ki-auf-sensiblen-daten-profil-statt-rohdaten]] — KI auf sensiblen Daten: **Profil statt Rohdaten** an
    die KI (Cloud reicht, keine teure Lokal-Hardware) · KI urteilt, **Code verifiziert** deterministisch ·
    De-Anon-Schlüssel **dreifach** schützen (`permissions.deny` + gitignore + Smoke-Test „nicht getrackt").
  - [[kopierte-bausteine-an-domaene-anpassen]] — aus Schwesterprojekt kopierte Agents/Commands/Templates an
    die neue Domäne anpassen (sonst „domänenfremde Leichen"); Smoke-Test darauf prüfen, nicht nur `{{…}}`-Grep.
  - [[lokal-only-kein-git-modus]] — bei sensiblen Privatdaten **kein Git** anbieten; dann Git an allen
    Stellen konsistent entfernen (settings/next/handover/PLAN/CLAUDE) + `vault/log.md` als Versionierung.
    **✅ eingebaut (2026-06-29)** — siehe unten.
  - [[kopierte-engine-auf-festen-seed-pruefen]] — übernimmt ein Scaffold Bestandscode, der Geheimhaltung
    durch Zufall erzeugt (Anonymisierung/Pseudonymisierung): auf feste Seeds greppen; Default Zufall pro
    Lauf + Seed in die lokale Schlüsseldatei; Gate: zwei Läufe → verschiedene Outputs.
  - [[anlieferungs-zone-und-beispieldaten-herkunft]] — Herkunft mitgebrachter Test-/Beispieldaten im
    Intake klären (echt/nachempfunden → nicht tracken) · gitignore auch für lose Root-Dateien (`/*.xlsx`) ·
    ~1 Woche nach Übergabe Repo-Hygiene nachprüfen.
  - [[gehirn-um-sensiblen-privatdaten-bestand]] — Gehirn um sensiblen Privatdaten-Bestand:
    `akte/` (PII) ↔ `vault/evidenz/` (PII-frei) trennen · hybrider Härtegrad (weicher Analyst, kein
    Dauer-Disclaimer, aber Belegtheit hart wg. Sachschaden) · Faktentreue-Gate als Verify.
  - [[pilot-werkstatt-ohne-bestandscode]] — Bestandscode nicht freigegeben, aber Datenstrukturen da →
    Werkstatt um den **Daten-Vertrag** scaffolden (Referenz-Baseline + Struktur-Validator als Gate;
    Stufe 2 „Code nach Freigabe" nur vorbereiten).
  - [[freigabe-protokoll-als-audit-feature]] — Vertraulichkeits-/Überzeugungs-Pilot: Freigabe-Protokoll
    (Echo→Vorhaben→Freigabe) als 🔒-Regel Nr. 1 + `vault/freigaben.md`-Audit + Freigabe-Stopp in `/next` +
    doppelte Riegel (deny zu Orga-Regel) — Kontrolle ist hier das Produkt.
  - [[bruecke-reale-request-form-testen]] — Brücke zu Fremd-Modellen gegen die REALE Harness-Request-Form
    testen (System-Message mitten im Verlauf!); Brücke = dünnster Sanitizer (Stdlib, gemockt getestet),
    Runtime-Fähigkeiten tagesaktuell verifizieren (LM Studio spricht Anthropic nativ, Stand 2026-07-08).
    **✅ eingebaut (2026-07-10)** — siehe unten.
  - [[leitplanken-aus-code-fuer-schwache-fahrer]] — schwache/fremde Fahrer befolgen Prosa-Regeln nicht
    (Wissen ≠ Handeln): Werkzeug statt Appell (Zerlege-Skript) · Riegel statt Bitte (deny, Overflow=Stop) ·
    Messung statt Behauptung (Selbst-Checks decken JEDES Kriterium) · Identität aussprechen („DU bist der
    Fahrer") · Settings-Drift einplanen. **✅ eingebaut (2026-07-10)** — siehe unten.
  - [[plan-gate-vor-feature-einbau-pruefen]] — vor dem Einbau eines Harness-Features Plan/Plattform prüfen
    (Abo/API · Pro/Max vs. Team/Enterprise · Windows): Artifact-Kommentare + Claude Tag sind Team/Enterprise-only.
    **✅ eingebaut (2026-09-07)** — siehe unten.
  - [[agents-md-import-statt-symlink]] — Claude Code liest `AGENTS.md` nicht; Multi-Agent-Repos per
    `@AGENTS.md`-Import in der CLAUDE.md (Windows: kein Symlink); Codex-Kopien nicht parallel pflegen.
    **✅ eingebaut (2026-09-07)** — `power-features.md` §5 + Smoke-Test-Punkt 6.
  - [[gate-befehle-woertlich-im-zielordner-ausfuehren]] — Smoke-Test fand zwei GATE-Befunde: nacktes `python`
    in sechs Gate-Befehlen (Windows-Store-Stub) und `subprocess(["claude"])` ohne `.CMD`-Auflösung. Regel: jeden
    dokumentierten Befehl wörtlich ausführen + ein echter Aufruf durch den gescaffoldeten Wrapper.
    **✅ eingebaut (2026-09-08)** — Smoke-Test-Punkt 7.
- **orchestration** —
- **memory**
  - [[fachwissen-seed-ehrlich-markieren]] — speist eine Wissensbasis kundengerichteten Output: Beleg-Pflicht
    je Seite + Seed-Wissen als `Status: Seed`/unsicher markieren + Belegtheits-Check im Gate (unbelegt=FAIL) +
    On-Demand-Recherche-Command. Nichts erfinden. **✅ eingebaut (2026-06-23)** — siehe unten.
- **templates**
  - [[rubrik-update-muss-templates-mitziehen]] — nach jedem Update der capability-Rubrik die
    `templates/` auf duplizierte Modell-Fakten sweepen (Fund: „xhigh meiden" + `sonnet-4-6` noch im
    CLAUDE.md-Template — **Sofort-Fix erledigt 2026-07-04**); zeitgebundene Fakten in Templates
    minimieren. **✅ eingebaut (2026-09-07)** — Sweep über references+templates+CLAUDE.md, Aliasse-Regel.
  - [[prompting-leitfaden-im-api-skill-nutzen]] — der `claude-api`-Skill trägt auch den Prompting-Leitfaden
    (Behavioral shifts je Modell + prompt-audit): Templates auf Druck-Sprache, Vorfilter-Reviews,
    Über-Delegation/-Verifikation auditieren. **✅ eingebaut (2026-09-08)** — `references/prompting-claude-5.md`
    + Reviewer/Builder/`/next`/`/gate`/Projekt-CLAUDE.md-Vorlage + Selbst-Update-Schritt 7.
  - [[plan-erledigte-scaffold-schritte-abhaken]] — vom Scaffold bereits verifizierte PLAN-Schritte als
    `[x]` (mit Commit) markieren, damit `/next` auf der ersten echten Aufgabe startet.
    **✅ eingebaut (2026-06-22, 2×: IDLE Game + Datenprüf-Agent)** — siehe unten.
- **handover** —
- **general**
  - [[zeitgebundene-methodik-fakten-stempeln]] — Modell-/Preis-/Feature-Aussagen mit „verifiziert
    <Datum>" stempeln; Re-Recherche wenn Stempel >4–6 Wochen alt; Routing muss zum **Abrechnungsmodell**
    passen (Fable nicht verdrahten — Grund seit 09/2026: Budget, nicht Wegfall). **✅ eingebaut (2026-09-07)**.
  - [[recherche-agent-prosa-ist-keine-quelle]] — harte Fakten (Preise, Event-Namen, Defaults) nur aus
    gebündeltem Skill/Doku mit URL; Recherche-Agent lag 3/4 daneben; Judge vor Einbau Pflicht.
    **✅ eingebaut (2026-09-07)** — siehe unten.
  - [[harness-version-aus-bundle-nicht-binary]] — Harness-Version aus dem Bundle-Pfad lesen (2.1.258),
    nicht aus `claude --version` im PATH (2.1.168 = veraltet); User auf Update hinweisen.
    **✅ eingebaut (2026-09-07)** — siehe unten.
  - [[watch-werkzeug-preflight-drift]] — `/watch` vor Video-Läufen selbst preflighten (`yt-dlp -U`,
    JS-Runtime, Whisper-Key gültig?); ohne Transkript Frames an Opus-Subagenten mit Rückgabe-Vertrag.
    **✅ eingebaut (2026-09-07)** — siehe unten.
  - [[mermaid-vor-push-rendern]] — README-Diagramme vor dem Push mit `mmdc` rendern; Labels quoten, keine
    Anführungszeichen im Label, `<br/>` statt `\n`. **✅ eingebaut (2026-09-08)** — Smoke-Test-Punkt 7.

## Eingebaute Verbesserungen (Lessons, die schon fest in references/templates wanderten)
*(Wenn ein Muster ≥2× auftrat und in die Methodik eingebaut wurde, hier vermerken — dann ist die
ursprüngliche Lesson erledigt.)*

- **2026-06-18 — Consent-zuerst-MCP-Check** (aus [[mcp-abhaengigkeit-pro-projekt-verdrahten]]):
  eingebaut in `references/phase-1-scaffold.md` §6 („MCP-Abhängigkeiten — Consent zuerst") +
  `references/self-improvement.md` Smoke-Test-Punkt 5. Kern: nie ungefragt fremde Configs/Projekte
  durchsuchen; User wählt den Weg (suchen/schicken/einrichten/PLAN-TODO/nichts); Token nur als `${ENV}`,
  `.mcp.json` gitignored.
- **2026-06-22 — drei Verbesserungen aus dem Datenprüf-Agent-Lauf:**
  - **„Meilenstein 0 / Scaffold-verifizierte Schritte als `[x]`"** (aus
    [[plan-erledigte-scaffold-schritte-abhaken]], 2× aufgetreten) → `templates/PLAN.md.template`
    (neuer „Meilenstein 0"-Block) + `references/phase-1-scaffold.md` Schritt 4.3.
  - **„Modus B: Gehirn um bestehenden Code"** (aus [[gehirn-um-bestehende-pipeline-scaffold]]) →
    `references/phase-1-scaffold.md` Schritt 2b.
  - **„Entscheidungen mit Beispiel + Analogie erklären"** (aus
    [[technische-entscheidung-mit-beispiel-erklaeren]]) → `references/phase-0-intake.md` Stil-Punkt 5.
- **2026-06-23 — zwei Verbesserungen aus dem Checklisten-Lauf:**
  - **„Struktur-Integritäts-Gate für binär/Office-Bestand"** (aus
    [[integritaets-gate-fuer-office-binaer-bestand]]) → `references/phase-1-scaffold.md` §2b („Determinismus
    als Gate" um den Binär-/Office-Fall erweitert: Struktur-Integrität gegen Baseline statt Byte-Identität).
  - **„Wissensbasis für belastbaren Output: Beleg-Pflicht + Seed-Markierung"** (aus
    [[fachwissen-seed-ehrlich-markieren]]) → `references/phase-3-memory.md` (neuer Absatz; verweist auf
    [[agent-haertegrad-nach-zweck]]).
  - **„Struktur-Gate gilt auch für erzeugte XML/strukturierte Artefakte (BPMN/SVG/JSON)"** (aus
    [[verwandte-faehigkeit-an-domaenengehirn-andocken]]) → `references/phase-1-scaffold.md` §2b erweitert
    (verwandte Fähigkeit andocken + Gate-Verallgemeinerung).
- **2026-06-29 — „Modus: lokal-only / kein Git"** (aus [[lokal-only-kein-git-modus]], 2× aufgetreten:
  Analyse-Agent + Privatarchiv): eingebaut in `references/phase-1-scaffold.md` §4b (neuer
  Unterabschnitt: Git ja/nein im Intake klären; bei kein-Git Git konsistent aus settings/next/handover/
  PLAN/CLAUDE entfernen + `vault/log.md` als Versionierung) + Hinweiszeile in `templates/settings.json.template`.
- **2026-07-10 — „Modus C: Fremder Fahrer im Claude-Harness"** (aus
  [[bruecke-reale-request-form-testen]] + [[leitplanken-aus-code-fuer-schwache-fahrer]]; Einbau auf
  ausdrücklichen User-Wunsch — neuer Projekt-Modus, wiederverwendbar für andere Lokal-Modelle wie
  Abo-KIs): eingebaut in `references/phase-1-scaffold.md` **Schritt 2c**. Kern: Zwei-Türen-Start ·
  Brücke als dünnster, gemockt getesteter Sanitizer · Verify mit realer Request-Form · Leitplanken aus
  Code (🪪-Identität, harte Zahlen, deny, Overflow=Stop, Mess-Pflicht, Settings-Checkliste) · Prüfstand
  + Scorecard mit Tür-A-Testat · Bausteine aus `Fremdmodell-Prüfstand` kopieren.
- **2026-09-07 — „Selbst-Update-Lauf" als fester Ablauf** (aus [[zeitgebundene-methodik-fakten-stempeln]] 2×,
  [[rubrik-update-muss-templates-mitziehen]], [[recherche-agent-prosa-ist-keine-quelle]],
  [[plan-gate-vor-feature-einbau-pruefen]], [[harness-version-aus-bundle-nicht-binary]],
  [[watch-werkzeug-preflight-drift]]): eingebaut in `references/self-improvement.md` §„Selbst-Update-Lauf"
  (Trigger · Harness-Version aus Bundle · Quellen-Hierarchie Skill/Doku > Agent-Prosa · `/watch`-Preflight ·
  Judge-Pflicht · Plan-Gate-Check · Sweep references+templates+CLAUDE.md · Stempel). Inhaltlich mitgezogen:
  `capability-rubric.md` (Claude-5-Familie, Preise, Fable-Abo-Regel, **Aliasse statt IDs**, `high` = Default),
  `power-features.md` (v2.1.258/263: Auto Mode Default + Settings-Fallen, `.claude/rules/` §4b, Artifacts §9c,
  `/loop` vs `/schedule` §9d, Workflows GA/Opt-in, Built-ins), `evals.md` §6 Stufe 3 (Workflow-Verify als
  Ausnahme), Templates (Aliasse, Deny-Härtung, Sicherheits-Abschnitt, To-do gelockert, „Eine Ebene höher").
- **2026-09-08 — „Prompt-Stil Claude 5"** (aus [[prompting-leitfaden-im-api-skill-nutzen]]): neue Referenz
  `references/prompting-claude-5.md` (Ziel+Grenzen+Grund · Scope-Absatz · Belege statt Behauptungen ·
  Coverage-first-Review `GATE/RISIKO/STIL` · Delegations-Schwelle · Kommunikation · Autonomie · Design-
  Richtungen · Effort · Fossilien-Check). Umgesetzt in `templates/agents/{reviewer,builder,researcher}.md`,
  `templates/commands/{next,gate,lesson}.md`, `project-CLAUDE.md.template` (Abschnitt „Arbeitsweise", Druck-
  Sprache raus), `phase-0-intake.md` (Design-Richtungen Hex/Schrift + Anti-Generik), `phase-2-orchestration.md`
  (Routing-Schwelle, Reviewer nur nicht-trivial), `phase-3-memory.md` (Vault durch Fable-Leitfaden bestätigt),
  `evals.md` §3, `skills-and-agents.md` §3, `phase-1-scaffold.md` 2c (Modus-C-Ausnahme rückverlinkt),
  `self-improvement.md` Schritt 7 (Prompt-Audit im Selbst-Update).
