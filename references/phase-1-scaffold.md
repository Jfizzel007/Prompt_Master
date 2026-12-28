# Phase 1 — Scaffold (Ordner + Struktur + Dateien + Obsidian-Vault)

**Ziel:** Aus der Spec ein sauber eingerichtetes Projekt anlegen.

## Schritt 1 — Zielordner klären (immer zuerst!)
- Frage den User nach dem **Zielordner** ("In welchem Ordner soll das Projekt entstehen?").
- Prüfe den Ordner: existiert er? Ist er leer? Liegt schon ein anderes Projekt drin?
  - Falls nicht leer / fremder Inhalt → **nachfragen**, nicht hineinschreiben. Ggf. Unterordner anlegen.
- Pfad **bestätigen lassen**, bevor du schreibst. (Surgical: nichts außerhalb des bestätigten Ordners anfassen.)

## Schritt 2 — Tech-Entscheidung festziehen
Auf Basis der Spec Engine/Sprache/Framework festlegen (oder die letzte offene Frage dazu klären).
Wähle das Einfachste, das den MVP trägt (Simplicity First).

## Schritt 2b — Modus bestimmen: Greenfield vs. „Gehirn um bestehenden Code"
Existiert der Code/das Tool **schon** und du baust nur das **Agenten-Gehirn drumherum** (kein Neubau)?
Dann weicht das Vorgehen ab (Meta-Lesson: `meta/lessons/gehirn-um-bestehende-pipeline-scaffold.md`):
- **Bestand sichten & sichern:** klären, welche Dateien „nie ändern" sind und welches **eine** Stück
  offen ist. Die „nie ändern"-Dateien per **`permissions.deny`** (Edit/Write) sperren + eine
  **Rollen-Disziplin-Tabelle** in die `CLAUDE.md` (was darf der Agent ändern, was nie).
- **PLAN = Inbetriebnahme + Rezept:** „Meilenstein 0" (Umgebung/Reproduktion/Datenschutz — vom Scaffold
  verifiziert `[x]`) + ein **wiederkehrendes Rezept** + die erste echte Aufgabe als erster `[ ]`.
- **Domänen-Commands** statt nur der fünf generischen — bilde den realen wiederkehrenden Loop ab.
- **Determinismus als Gate:** existierenden Output **byte-identisch reproduzieren** ist ein gültiger,
  billiger Verify (statt neue Tests zu erfinden). **Bei binärem/Office-Bestand** (Excel/Word/PDF mit
  bedeutungstragendem Format) ist Byte-Identität unmöglich → stattdessen ein **Struktur-Integritäts-Gate
  gegen das Original (`--baseline`)**: zähl-/eigenschaftsbasiert vergleichen (Farb-/Stil-Zellen,
  Kommentare, Blätter/Abschnitte, Verknüpfungen) + Platzhalter-Scan für kundengerichtete Dateien; und den
  **Roundtrip (laden→edit→speichern) vor der Doku beweisen**. Dieselbe Gate-Idee trägt auch für
  **strukturierte Text-/XML-Artefakte, die das Projekt *erzeugt*** (BPMN/SVG/JSON): wohlgeformt · interne
  Referenzen gehen auf · Pflicht-Struktur vorhanden (z. B. BPMN-DI/Layout).
  (Meta-Lessons: `meta/lessons/integritaets-gate-fuer-office-binaer-bestand.md`,
  `meta/lessons/verwandte-faehigkeit-an-domaenengehirn-andocken.md`.)

## Schritt 2c — Modus C: **Fremder Fahrer im Claude-Harness** (lokales Modell / Fremd-Anbieter)
Will der User ein **anderes Modell** das Claude-Code-Harness fahren lassen (lokal via LM Studio/
Ollama oder eine Fremd-API) — gleiche CLAUDE.md, Commands, Tools? Dann gilt zusätzlich
(Referenz-Lauf: `Fremdmodell-Prüfstand`, 2026-07; Meta-Lessons:
`meta/lessons/bruecke-reale-request-form-testen.md`, `meta/lessons/leitplanken-aus-code-fuer-schwache-fahrer.md`):
- **Zwei Türen:** Umleitung (`ANTHROPIC_BASE_URL`) NIE fest verdrahten (weder settings noch `setx`),
  nur per **Start-Skript** — Tür A (echtes Claude) bleibt für Wartung/Testat sauber. Troubleshooting-
  Eintrag für „vergessene dauerhafte Umleitung" vorsehen (kapert sonst alle Sessions).
- **Brücke = dünnster Sanitizer:** Erst prüfen, was der Runtime **nativ** kann (LM Studio spricht
  `/v1/messages` nativ — zuletzt verifiziert 2026-07-08; beim nächsten Modus-C-Lauf gegen die aktuelle
  LM-Studio-Version neu prüfen). Nur das Delta sanitizen (Praxis-Fall:
  System-Messages **mitten** im Verlauf → `user` umbenennen; Chat-Templates sind strenger als APIs).
  Stdlib, im Projekt, **gegen Mock getestet** ausliefern.
- **Verify mit REALER Request-Form:** Stufen-Skript (Server → Chat → Tool-Call → Proxy); die
  Proxy-Stufe stellt die echte Harness-Anfrage nach (System-Block mitten im Verlauf + Tool-Schema) —
  nie nur Hello-World. Stufen-Nummern werden zur Diagnose-Sprache mit dem User.
- **Leitplanken aus Code, nicht Prosa** (schwache Fahrer wissen Regeln, befolgen sie aber nicht — die
  De-Prescribe-Regel aus `references/prompting-claude-5.md` gilt für Claude 5, **hier bewusst nicht**):
  🪪-Identitäts-Absatz in CLAUDE.md („DU, der Leser, BIST der Fahrer — Ich-Form") · harte Zahlen statt
  Prinzipien (>300 Zeilen → nie am Stück; **Zerlege-Skript beilegen**) · `permissions.deny` auf alle
  Originale · Runtime-Überlauf auf „Stoppen" (nie „Mitte kürzen") · Selbst-Checks decken **jedes**
  zählbare Kriterium (Messung statt Behauptung) · empfohlene Runtime-Settings als Checkliste mit
  Abhak-Gate (Doku allein driftet — Praxis: 124K statt 64K gesetzt).
- **Prüfstand vor echter Arbeit:** gestufte T-Aufgaben + **Scorecard** mit Spalte „Geprüft (Tür A)" —
  Selbstbericht ≠ Wahrheit, Tür A testiert (fing im ersten Lauf einen falschen PASS). Kontext-Verbrauch
  mitmessen; die Auto-Kompression des Harness greift bei kleinen Fenstern **zu spät** → kleine Sessions,
  eine Aufgabe pro Session.
- **Bewährte Bausteine kopieren** statt neu bauen: `bridge/mini_proxy.py`, `bridge/verify_bridge.py`,
  `tools/split_handbuch.py`, T-Aufgaben + Scorecard aus `Fremdmodell-Prüfstand` — dabei an die neue
  Domäne anpassen (`meta/lessons/kopierte-bausteine-an-domaene-anpassen.md`).

## Schritt 3 — Verzeichnis-Hierarchie anlegen
Lege eine schlanke, projekttypgerechte Struktur an. Grundgerüst (anpassen):

```
<projekt>/
  CLAUDE.md              # aus templates/project-CLAUDE.md.template, projektspezifisch gefüllt
  spec.md                # die Spec aus Phase 0
  PLAN.md                # aus templates/PLAN.md.template
  src/                   # oder engine-spezifisch
  assets/                # referenzbilder, art, sound
  tests/                 # bzw. verify/ (Phase 2)
  vault/                 # Obsidian-Vault (Phase 3) — langes Gedächtnis
  .claude/
    settings.json        # aus templates/settings.json.template: Permissions (deny = harte Schicht) + Hooks
    commands/            # aus templates/commands/: next/gate/lesson/dream/handover
    rules/               # optional: bereichs-/pfadspezifische Regeln mit paths:-Frontmatter (power-features §4b)
    skills/              # projekt-eigene Skills (nur bei Bedarf, Phase 2)
    agents/              # aus templates/agents/: builder/reviewer (+ researcher bei Bedarf)
  .gitignore             # projekttypgerecht
```

- Bei UI-Projekten zusätzlich `design/` für die HTML-Design-Richtungen aus Phase 0.
- Keine leeren „Zukunfts"-Ordner anlegen, die der MVP nicht braucht.

## Schritt 4 — Kern-Dateien schreiben
1. **`spec.md`** — die in Phase 0 erarbeitete Spec, aus `templates/spec.md.template` (Platzhalter füllen).
2. **`CLAUDE.md`** — aus `templates/project-CLAUDE.md.template`, alle Platzhalter füllen:
   `{{PROJEKTNAME}}` · `{{EIN_SATZ_ZIEL}}` · `{{PROJEKTTYP}}` · `{{TECH_STACK}}` · `{{CODE_KONVENTIONEN}}` ·
   `{{VERIFY_BEFEHL}}` (2×) · `{{SENSIBLE_PFADE}}` (projektspezifische Deny-Pfade wie `_rohdaten/`,
   `akte/` — dieselben wie in `settings.json`; gibt es keine: „keine weiteren"). Routing/Vault-Abschnitte
   sind vorgefüllt (Aliasse `opus`/`sonnet`) und bleiben stehen.
3. **`PLAN.md`** — aus `templates/PLAN.md.template`: MVP in **kleine, verifizierbare Schritte**
   zerlegen (jeder Schritt mit klarem Erfolgskriterium → Hill-Climbing-fähig; wo möglich eine
   Probe abseits des Happy Path). **Vom Scaffold bereits verifizierte Schritte** (Boot/Gate grün,
   Git init, Reproduktion) direkt als **`[x]` mit Commit-Verweis** unter „Meilenstein 0" eintragen,
   damit `/next` auf der ersten **offenen** = echten Aufgabe startet.
   (Meta-Lesson: `meta/lessons/plan-erledigte-scaffold-schritte-abhaken.md`.)
4. **Obsidian-Vault** unter `vault/` — siehe `references/phase-3-memory.md` (Struktur kopieren aus
   `templates/vault/`, `purpose.md`/`index.md` mit Projektinfos füllen).
5. **`.claude/settings.json`** — aus `templates/settings.json.template`: `{{VERIFY_BEFEHL}}`/
   `{{BUILD_BEFEHL}}` durch die echten Projekt-Befehle ersetzen (→ autonomer Lauf ohne
   Permission-Stopps), Secrets-Deny **projektspezifisch erweitern** (Auto Mode ist Start-Default — Deny ist
   die tragende Schutzschicht, greift in jedem Modus). **Kein `defaultMode`** ins Projekt schreiben (wirkt
   nicht; `power-features.md` §4). Formatter-Hook: echten Befehl eintragen **oder den ganzen `hooks`-Block
   entfernen** (kein Platzhalter-Müll hinterlassen!). Windows-tauglich halten.
6. **`.claude/commands/`** — die 5 Commands aus `templates/commands/` kopieren und in
   `next.md`/`gate.md` projektspezifische Stellen prüfen (Verify-Befehl wird aus CLAUDE.md gelesen
   — meist 1:1 kopierbar).

## Schritt 4b — Git initialisieren (Default-Sicherheitsnetz)
- `git init` + projekttypgerechte `.gitignore` (Engine/Sprache; `vault/` bleibt IM Repo —
  Gedächtnis gehört versioniert; `.claude/settings.local.json` ignorieren).
- Nach fertigem Scaffold: **erster Commit** („scaffold: projekt aufgesetzt").
- Regel ins Projekt (steht im CLAUDE.md-Template): **Commit nach jedem bestandenen Gate.**

### Modus: lokal-only / kein Git (bei sensiblen Privatdaten — bewusst klären!)
Bei **sensiblen Privatdaten** (z. B. Recht, Finanzen) im Intake
**Git ja/nein** aktiv fragen. Will der User **kein Repo** (häufig genau hier — nichts soll versehentlich
committet/gepusht werden), dann Git **an ALLEN Stellen konsistent entfernen** (sonst „git-Leichen"):
- **`settings.json`** — keine `git add/commit`-Allows (Block weglassen).
- **`commands/next.md` + `handover.md`** — „committen" → **Eintrag in `vault/log.md`** ersetzen.
- **`commands/dream.md`** — `git log` streichen, `log.md` liefert den Kontext.
- **`PLAN.md`** — keinen Commit-Verweis; „Meilenstein 0" ohne Git-Schritt.
- **`CLAUDE.md`** — Abschnitt „Versionierung ohne Git": Nachvollziehbarkeit via **`vault/log.md`** +
  **immutable Roh-Baseline** (`_rohdaten/` per `permissions.deny`), gegen die sich der Stand prüfen lässt.
- Optional **einmal** anbieten: rein-lokales Git (nie gepusht) als Rollback-Netz — Default aber aus.
(Meta-Lessons: `meta/lessons/lokal-only-kein-git-modus.md`, `meta/lessons/gehirn-um-sensiblen-privatdaten-bestand.md`.)

## Schritt 5 — Verifikation vorbereiten (Übergabe an Phase 2)
Lege fest, **wie man prüft, ob etwas funktioniert** (Befehl/Skript/Browser-Check). Das ist das Gate,
an dem später das Modell-Routing eskaliert. Details: `references/phase-2-orchestration.md`.
- Wo sinnvoll, Artefakte **agent-nativ prüfbar** bauen (Tests / `verify`-Befehl; bei UI: Zustand
  maschinenlesbar, optional Playwright/Screenshots) — siehe `references/skills-and-agents.md` §6.

## Schritt 6 — Tools/Agenten/Skills NUR bei Bedarf
- **Skill-Finder zuerst:** reichen Claude-Code-Primitives oder ein vorhandener Skill
  (global `~/.claude/skills/`, projekt `.claude/skills/`)? Dann **nichts** Neues bauen.
- Nur bei **wiederkehrendem**, klar abgegrenztem Bedarf → projekt-eigenen Agent/Skill anlegen.
  Methodik (Struktur, `description`=Trigger, Roster, Modellwahl): `references/skills-and-agents.md`.
- **Agent-Vorlagen:** `templates/agents/builder.md` + `reviewer.md` (+ `researcher.md` bei
  rechercheintensiven Projekten) mit `model`/`effort`/`tools` →
  nach `<projekt>/.claude/agents/` kopieren & anpassen.
- Wenige, scharf beschriebene Einheiten (Auffindbarkeit!).

### MCP-Abhängigkeiten — **Consent zuerst** (nicht ungefragt suchen!)
Hängt die geplante Pipeline an einem **MCP** (z. B. PixelLab für Pixel-Art, Playwright für UI-Checks)?
MCP-Server sind in Claude Code **pro Projekt** (`<projekt>/.mcp.json`), nicht automatisch global — ein
global wirkender Agent (z. B. `pixellab-meister`) heißt **nicht**, dass sein MCP im Zielordner verbunden ist.
- **NIEMALS** ungefragt die Maschine, globale Configs oder **andere Projekte** des Users durchsuchen
  (dort liegen evtl. fremde Tokens/Daten — bei Übergabe an Dritte tabu).
- **Den User fragen und den Weg WÄHLEN lassen:** (a) *suchen* darf ich? · (b) *schickst* du mir die
  Config? · (c) soll ich es für den Zielordner *einrichten*? · (d) nur als **TODO in `PLAN.md`**
  vertagen? · (e) *nichts* (Fallback/später).
- **Erst auf dem gewählten Weg** handeln. Beim Einrichten: `<projekt>/.mcp.json` mit **`${ENV_VAR}`**-
  Token (nie inline!) + `.mcp.json` in `.gitignore`; dem User `setx VAR "<token>"` nennen; Hinweis, dass
  Claude Code beim Start fragt, ob Projekt-MCP-Server aktiviert werden → bestätigen.
- Im **Smoke-Test** mit prüfen (siehe `references/self-improvement.md`).
(Meta-Lesson: `meta/lessons/mcp-abhaengigkeit-pro-projekt-verdrahten.md`.)

## Abschluss Phase 1
Kurz zusammenfassen, was angelegt wurde (Baum zeigen), dann zu Phase 2.
