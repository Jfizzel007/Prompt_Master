# Meta-Log — Scaffolding-Läufe des Prompt Masters

> Ein kurzer Eintrag pro Lauf (von `/retro` geschrieben). Datum · neutrale Projektbezeichnung/Typ ·
> was gut lief · was hakte · Lessons-Slugs. Chronologisch, neueste oben.
> Das Repo ist öffentlich: keine echten Pfade oder Projektnamen eintragen.

<!-- Vorlage:
## JJJJ-MM-TT — <neutrale Projektbezeichnung> (<Typ>)
- **Gut:** <…>
- **Reibung:** <…>
- **Lessons:** [[slug-1]], [[slug-2]]
-->

## 2026-09-08 — Schreib-Coach (Python-CLI + Claude-Code-Coach)
- **Zielordner:** `<separater Projektordner>` (leer angeliefert; Git initialisiert, 2 Commits)
- **Gut:** Brief als Ideensammlung behandelt, nicht als Spec → Kern war das **Fachwissen**: Researcher-Lauf
  mit Belegpflicht (19 Quellen) → 6 Wissensseiten mit Status im Vault **vor** dem Code · Härtegrad „weicher
  Coach + zwei feste Regeln" · Interview als erster PLAN-Schritt, weil noch kein Datenbestand da war ·
  Backend = `claude -p --json-schema` (live verifiziert, kommt als `structured_output`-Objekt) · PDF über
  Edge headless statt WeasyPrint · Datenschutz-Kette (gitignore inkl. Root-Anlieferung, Hook mit Live-Probe,
  deny in settings, path-scoped Rule) · Meilenstein 0 real grün (12 Tests, `--strict`-Gate).
- **Reibung:** Smoke-Test FAIL mit zwei echten GATE-Befunden — nacktes `python` in sechs Gate-Befehlen
  (Windows-Store-Stub) und `subprocess(["claude"])` ohne `.CMD`-Auflösung; beide hätte nur ein wörtlicher
  Befehls-Lauf bzw. ein Aufruf durch den Wrapper gefunden · Python-Ersetzungsskript scheiterte zweimal an
  Backslashes (Lambda-Replacement nötig) · Judge/Smoke-Agent darf keinen Modell-Aufruf machen → selbst
  nachgeholt.
- **Lessons:** [[gate-befehle-woertlich-im-zielordner-ausfuehren]] (→ Smoke-Test-Punkt 7),
  [[wissens-vault-vor-pipeline]], [[mermaid-vor-push-rendern]]; bestätigt:
  [[agent-haertegrad-nach-zweck]] (3×), [[fachwissen-seed-ehrlich-markieren]], [[plan-erledigte-scaffold-schritte-abhaken]].

## 2026-09-08 — Selbst-Update Teil 2: Prompting-Leitfaden Claude 5
- **Zielordner:** — (Meta-Arbeit; Quelle: gebündelter `claude-api`-Skill `model-migration.md` §Behavioral
  shifts Fable 5.1/Opus 5/Sonnet 5 + `prompt-audit.md`; verifiziert 2026-09-08)
- **Gut:** Lücke des Vortags geschlossen (Fakten-Refresh ≠ Stil-Audit) · neue Referenz
  `prompting-claude-5.md` mit den wörtlichen Mustern (Scope, Belege, Coverage-first-Review, Delegations-
  Schwelle, Autonomie, Design-Richtungen, Fossilien-Check) · Templates umgebaut (Reviewer, Builder, `/next`,
  `/gate`, Projekt-CLAUDE.md ohne Druck-Sprache, neuer Abschnitt „Arbeitsweise") · Vault-Prinzip durch
  Anthropic-Leitfaden bestätigt („memory surface: one lesson per file").
- **Reibung:** die Prompting-Abschnitte lagen im selben Skill, den ich am Vortag für Preise gelesen hatte —
  progressive disclosure schnitt zu früh ab. Außerdem `claude update` scheiterte an eigener Registry-Prüfung
  (npm direkt: 2.1.168 → 2.1.263); Whisper zeigte, dass die drei Demos musik-only sind (kein Verlust).
- **Lessons:** [[prompting-leitfaden-im-api-skill-nutzen]] (direkt eingebaut: Selbst-Update-Schritt 7).

## 2026-09-07 — Selbst-Update mit Judge-Prüfung
- **Zielordner:** — (Meta-Arbeit am Prompt Master selbst; Harness-Bundle 2.1.258, neuester Release 2.1.263)
- **Quellen:** 4 YouTube-Videos via `/watch` (Claude-Code-Team-Talk 2026-09-02 mit Transkript; 3 Fable-5.1-
  Demos nur Frames → je ein Opus-Subagent) · `claude-code-guide`-Agent · gebündelter `claude-api`-Skill ·
  Judge (Opus, max, Web) · eigene WebFetches (model-config, permission-modes, memory, changelog, Fable-Plan).
- **Gut:** Judge als zweite Meinung fing **drei falsche Fakten** des Rechercheagenten (Opus-5-Preis, Hook-
  Event-Namen, xhigh-Default) und zwei Plan-Gate-Fehler (Artifact-Kommentare, Claude Tag) **vor** dem Einbau ·
  Frame-Analyse lieferte wörtliche TUI-Texte (ultracode-Anzeige, 3 Explore-Agenten, Freigabe-Rückfrage) ·
  größter Gewinn: `.claude/rules/` mit `paths:` als nativer Kontext-Hygiene-Mechanismus + Auto-Mode-
  Sicherheitsfolgen (Deny = tragende Schicht, `defaultMode`-Falle) · Fable-Abo-Aussage korrigiert (dauerhaft;
  Max 50 %, Pro Credits).
- **Reibung:** `/watch` scheiterte zweimal (yt-dlp alt, kein JS-Runtime, Groq-Key abgelaufen → 3 Videos ohne
  Transkript) · `claude --version` im PATH (2.1.168) ≠ Harness (2.1.258) · „`xhigh` meiden" stand noch in
  `skills-and-agents.md` (Sweep-Lücke Juli) · untracked `AGENTS.md` (Codex-Kopie) im Repo · Rechercheagent-
  Prosa sah belegt aus, war es nicht.
- **Lessons:** [[watch-werkzeug-preflight-drift]], [[harness-version-aus-bundle-nicht-binary]],
  [[recherche-agent-prosa-ist-keine-quelle]], [[plan-gate-vor-feature-einbau-pruefen]],
  [[agents-md-import-statt-symlink]] — alle sechs direkt in `self-improvement.md` §Selbst-Update-Lauf /
  Smoke-Test-Punkt 6 eingebaut; promotet dabei: [[zeitgebundene-methodik-fakten-stempeln]] (2×) und
  [[rubrik-update-muss-templates-mitziehen]].

## 2026-07-10 — Fremdmodell-Prüfstand (Novum: fremdes Lokal-Modell fährt das Claude-Code-Harness)
- **Zielordner:** `<separater Projektordner>`
- **Gut:** Recherche vor Zusage (Agents-A1: 35B-MoE/A3B, Fakten gestempelt) · Zwei-Türen-Design
  (Umleitung nur per Skript) machte stale `setx`-Umleitung sofort diagnostizierbar · portable
  Stdlib-Gates liefen auf fremdem Rechner unverändert · verify_bridge-**Stufen** wurden zur
  gemeinsamen Diagnose-Sprache („Stufe 3 PASS") · Mini-Proxy vor Auslieferung gegen
  Mock verifiziert · **Scorecard-Design „Selbstbericht ≠ Wahrheit" fing beim ersten Testat einen
  falschen PASS** (T3: 2 statt 3 Sätze) · Fahrer-Leistung insgesamt stark (5×PASS/1×TEIL/1×FAIL,
  saubere Vault-Disziplin, ordentlicher T7-Code).
- **Reibung:** Brücken-Design ging am realen Problem vorbei (LiteLLM geplant; echter Blocker:
  System-Message mitten im Verlauf vs. Chat-Template → eigener Mini-Proxy) · Kontext-Crash am
  echten Handbuch (Prosa-Regel bekannt, trotzdem 5.600 Zeilen am Stück gelesen; LM-Studio-Settings
  wichen von Empfehlung ab: 124K statt 64K, Überlauf „Mitte kürzen") · Identitäts-Lücke in der
  CLAUDE.md (das Modell hielt sich nicht für den angesprochenen Fahrer) · Kleinfund Smoke-Test:
  User-Setup-Schritte brauchen explizite Abhak-Anweisung (§4↔PLAN-Versatz).
- **Lessons:** [[bruecke-reale-request-form-testen]], [[leitplanken-aus-code-fuer-schwache-fahrer]]

## 2026-07-04 — Import-Werkstatt (Pilot: Vertraulichkeits-Modus, lokal-only, ohne Bestandscode)
- **Zielordner:** `<separater Projektordner>`
- **Gut:** Beispieldaten früh per Skript analysiert → Spec saß im ersten Anlauf · Validator-Probe fand vor
  Übergabe einen echten Bug (tuple.__name__) · Smoke-Test **PASS ohne Befunde** (erster Lauf mit null
  Funden) · lokal-only/kein-Git-Modus (3. Anwendung) griff reibungslos inkl. settings-Template-Hinweis.
- **Reibung:** Neuer Härtegrad „Freigabe-Protokoll vor jeder Aktion" war kein bekanntes Muster (jetzt
  Lesson) · Modus B passte nicht (Code nicht verfügbar) → neue Variante „Pilot um den Daten-Vertrag" ·
  `project-CLAUDE.md.template` widersprach der Rubrik (xhigh/sonnet-4-6) — Handkorrektur nötig.
- **Lessons:** [[pilot-werkstatt-ohne-bestandscode]], [[freigabe-protokoll-als-audit-feature]],
  [[rubrik-update-muss-templates-mitziehen]]

## 2026-07-03 — Selbst-Update: Claude-5-Familie + Claude Code v2.1.198 (Recherche-Lauf, kein Scaffolding)
- **Gut:** Zwei-Quellen-Recherche (claude-api-Skill für Modelle/Preise + claude-code-guide-Agent für
  Harness-Features) statt Gedächtnis · Funde: „xhigh meiden" überholt (jetzt offiziell für Coding/Agentic
  empfohlen) · Sonnet 5 ≈ Opus-Coding-Qualität → Delegations-Schwelle großzügiger · Fable 5 = neue
  Spitzenklasse, aber im Abo nur befristet (ab ~07.07. API-only) → NICHT in Projekt-Routing
  verdrahten · neue Features dokumentiert (Dynamic Workflows/ultracode, /code-review ultra,
  Background-Sessions, Nested Subagents, maxTurns-Bug, /fast on|off).
- **Eingebaut:** capability-rubric (Tabelle+Preise+Abo-Warnung+Effort neu), power-features (v2.1.198,
  §9b Multi-Agent neu, Built-ins-Tabelle), phase-2-orchestration (Sonnet 5), CLAUDE.md-Empfehlungsblock.
- **Lessons:** [[zeitgebundene-methodik-fakten-stempeln]]

## 2026-07-02 — Nachprüfung: Anonymisierungs-Werkzeug (Streamlit-GUI)
- **Zielordner:** `<separater Projektordner>`
- **Gut:** Projekt lebt — 10+ Commits, Leak-Check-Feature, eigene Vault-Lesson (Leaf-basierte
  Spalten-Heuristik gegen Über-Anonymisierung) · Guardrails (Schlüsseldatei deny+gitignore, `output/`
  lokal) hielten.
- **Reibung:** lose Tabellen im Root und Beispieldateien waren von keiner gitignore-Regel abgedeckt →
  gehärtet (`testdaten/`, `/*.xlsx`) · `/retro` des Original-Laufs war vergessen worden.
- **Verbesserungsrunde:** Code-Review fand einen **festen Seed** in der beim Scaffold kopierten Engine →
  Zufalls-Seed pro Lauf in der lokalen Schlüsseldatei, Gate 13/13 PASS. Gates brauchen synthetische
  Join-Daten, weil anonymisierte Beispiel-Mappen nur die Struktur zeigen.
- **Lessons:** [[anlieferungs-zone-und-beispieldaten-herkunft]], [[kopierte-engine-auf-festen-seed-pruefen]]

## 2026-06-29 — Privatarchiv („Gehirn um sensiblen Privatdaten-Bestand")
- **Zielordner:** `<separater Projektordner>` (in-place)
- **Gut:** Modus B passte sofort · **akte/ (PII) ↔ vault/evidenz/ (PII-frei) getrennt** (Datenschutz
  strukturell) · **hybrider Härtegrad** (weicher, streitbarer Analyst, aber Belegtheit hart) ·
  **Faktentreue-Gate** (`faktencheck.py` PASS; eingeschleuster unbelegter Satz + Platzhalter → FAIL) ·
  `_rohdaten/` via `permissions.deny` · **kein Git** sauber durch `vault/log.md` ersetzt · Smoke-Test PASS.
- **Reibung:** „kein Git" zwang konsistentes Entfernen an 5 Stellen (settings/next/handover/PLAN/CLAUDE) —
  die Methodik kannte den Modus nicht.
- **Lessons:** [[lokal-only-kein-git-modus]] (⏫ promotion-reif, 2×), [[gehirn-um-sensiblen-privatdaten-bestand]]

## 2026-06-23 — Checklisten-Werkzeug (Agent um bestehende Excel-Checklisten, „Gehirn um Bestand")
- **Zielordner:** `<separater Projektordner>` (in-place)
- **Gut:** **Excel-Integritäts-Gate** (`xlsx_check.py`: Farbzellen/Kommentare gegen Original-Baseline +
  Platzhalter-Scan) **+ Roundtrip bewiesen (164 Farbzellen/33 Kommentare) VOR der Doku** · Originale via
  `permissions.deny` + saubere `vorlagen/`-Kopien · **Anti-Halluzination:** Beleg-Pflicht in der
  Wissensbasis, reviewer prüft Belegtheit, unbelegte Startseite ehrlich als `Seed/unsicher` ·
  On-Demand-Wissen und Domänen-Commands · Härtegrad gemischt (weicher Modus + 3 harte Guardrails) ·
  Smoke-Test PASS.
- **Reibung:** keine nennenswerte. Lauf bestätigte [[gehirn-um-bestehende-pipeline-scaffold]] +
  [[agent-haertegrad-nach-zweck]].
- **Lessons:** [[integritaets-gate-fuer-office-binaer-bestand]], [[fachwissen-seed-ehrlich-markieren]]

## 2026-06-27 — Datencheck-Pipeline (Schwesterprojekt: KI prüft Daten gegen eine Checkliste)
- **Zielordner:** `<separater Projektordner>`
- **Gut:** **Profil-statt-Rohdaten**-Architektur (löst Datenschutz und Hardware-Frage auf einmal) ·
  **maschinenlesbares Soll** (`checkliste_soll.json`) + **deterministisches Treue-Gate** (`abgleich_check.py`)
  (PASS; erfundene Spalte → FAIL) · **Schlüssel dreifach geschützt** (deny+gitignore+Smoke-Test) ·
  bestehende Profiler-Bausteine wiederverwendet · Smoke-Test PASS.
- **Reibung:** kopierte `builder`/`reviewer` redeten noch von Excel (Schwesterprojekt) → Smoke-Test fand es,
  angepasst. Bewusst **separates** Projekt statt andocken (anderer Workflow/Guardrails).
- **Lessons:** [[ki-auf-sensiblen-daten-profil-statt-rohdaten]], [[kopierte-bausteine-an-domaene-anpassen]];
  Abgrenzung ergänzt in [[verwandte-faehigkeit-an-domaenengehirn-andocken]].

## 2026-06-23 — Checklisten-Werkzeug: BPMN-Fähigkeit nachgerüstet (Erweiterung nach Übergabe)
- **Zielordner:** `<separater Projektordner>`
- **Gut:** verwandte Ausgabe-Art (BPMN-Schaubilder) **ans bestehende Domänengehirn angedockt** statt zweites
  Projekt (geteiltes `vault/branchen/` + Guardrails) · eigenes deterministisches **Struktur-Gate**
  `bpmn_check.py` (wohlgeformt · Refs gehen auf · DI/Layout) · echtes BPMN-Beispiel erzeugt & validiert ·
  Render **nicht vorab schwer eingebaut**, sondern Agent zum **On-Demand-Selbstbau** befähigt (Umgebung
  vorab geprüft: Node v24/npx, Pillow, cairosvg) + 3 Darstellungs-Stufen.
- **Reibung:** keine.
- **Lessons:** [[verwandte-faehigkeit-an-domaenengehirn-andocken]], [[darstellung-render-werkzeug-on-demand]]

## 2026-06-22 — Analyse-Agent für anonymisierte Daten (2. Projekt der Session)
- **Zielordner:** `<separater Projektordner>` (frisch; **kein Git**)
- **Gut:** zweiter Agent aus demselben Bestand schnell aufgesetzt (Skripte kopiert) · **Weg B (rein agentisch)
  mit „Code als Werkzeug"** gegen das Genauigkeitsrisiko · Datenschutz hart via `permissions.deny` +
  Token-Selbstcheck · Verknüpfungsketten + Vollständigkeitsregeln als Vault-Domänenwissen · Smoke-Test PASS.
- **Reibung:** kaum — Lauf lief glatt; bestätigte [[gehirn-um-bestehende-pipeline-scaffold]].
- **Lessons:** [[agent-haertegrad-nach-zweck]] (Härtegrad nach Zweck — hart=belastbar nach außen, weich=intern-explorativ).

## 2026-06-22 — Datenprüf-Agent (Werkzeug-Agent um fertige Python-Pipeline, CLI/lokal)
- **Zielordner:** `<separater Projektordner>` (in-place; Code existierte schon)
- **Gut:** Briefing früh gegen Ordner abgeglichen → fehlende Skripte nachgeliefert · Vorlage↔SCHEMA-Check
  fand die **Umlaut-Falle** (→ Vault) · Brücke **byte-identisch** reproduziert (ehrliches Gate) ·
  Bestandscode via `permissions.deny` geschützt · domänen-Commands (`/neue-quelle` `/bericht` `/zweitsicht`)
  + **Treue-Check als Refute-Judge** · Smoke-Test PASS.
- **Reibung:** Standard-Scaffold/PLAN-Template auf Greenfield ausgelegt → für „Gehirn um Pipeline"
  umgebaut · DRY-Entscheidung zuerst zu abstrakt erklärt, mit Beispiel + Analogie klar ·
  Dubletten im gelieferten Ordner.
- **Lessons:** [[gehirn-um-bestehende-pipeline-scaffold]], [[technische-entscheidung-mit-beispiel-erklaeren]],
  [[geliefertes-briefing-gegen-ordner-abgleichen]]
- **Promotion-reif:** [[plan-erledigte-scaffold-schritte-abhaken]] (jetzt 2× — IDLE Game + dieser Lauf).

## 2026-06-18 — IDLE Game (Godot-Idle-RPG, Desktop)
- **Zielordner:** `<separater Projektordner>`
- **Gut:** Trailer per `/watch` real ausgewertet (statt geraten) · Spec sofort vom User bestätigt ·
  **Gate von Tag 1 echt grün** (eigener abhängigkeitsfreier SceneTree-Test-Harness, vor Übergabe
  verifiziert) · Pixel-Art-Agent nicht nachgebaut (global wiederverwendet) · Vor-Start-Review fand
  echte Verbesserungen.
- **Reibung:** PixelLab-MCP nicht fürs Zielprojekt verdrahtet (erst nach Übergabe bemerkt) · kein GUI-`run`-Helfer
  beim ersten Scaffold (nur headless `verify`) · ein bereits verifizierter PLAN-Schritt stand als offen.
- **Lessons:** [[mcp-abhaengigkeit-pro-projekt-verdrahten]],
  [[verify-und-run-helfer-fuer-engine-projekte]], [[plan-erledigte-scaffold-schritte-abhaken]]
