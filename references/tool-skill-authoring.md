# Tools & Skills bauen — wie Claude sie sich am besten selbst baut

> Quelle: Anthropics offizielle Leitfäden „Writing effective tools for AI agents" und „Skill authoring
> best practices" (geprüft 06/2026). Das hier ist die **Bau-Anleitung**, die `skills-and-agents.md`
> (Wann-baue-ich-was) ergänzt. Kernsatz aus den Docs: **Du brauchst kein „Skill-zum-Skill-Bauen" —
> Claude kennt das Format nativ.** Sag „bau mir einen Skill für X", und es entsteht ein korrektes
> SKILL.md. Diese Datei macht das Ergebnis *gut* statt nur *vorhanden*.

## 0) Die wichtigste Methode: Claude A baut, Claude B testet (offiziell empfohlen)
Der von Anthropic empfohlene Workflow — und er passt 1:1 auf unsere Orchestrator/Subagent-Struktur:
1. **Aufgabe einmal OHNE Skill lösen** (normales Prompting). Dabei merken: *welchen Kontext gebe ich
   immer wieder?* (Tabellennamen, Regeln wie „Testkonten ausschließen", Befehle).
2. **Claude A** (Orchestrator) destilliert das Wiederholte zu einem Skill.
3. **Claude B** (frischer Subagent mit geladenem Skill) löst eine **ähnliche** Aufgabe.
4. **Beobachten, was B falsch/übersieht** → mit konkretem Befund zurück zu A → nachschärfen → erneut B.
> „Claude A understands agent needs, you provide domain expertise, Claude B reveals gaps through real
> usage." Das ist Hill-Climbing (siehe `evals.md`) angewandt auf Skills.

## 1) Eval ZUERST, Doku danach (gegen „Skills für eingebildete Probleme")
> „Create evaluations BEFORE writing extensive documentation."
1. **Lücke finden:** Claude die echte Aufgabe ohne Skill machen lassen, Fehler/fehlenden Kontext notieren.
2. **3 Eval-Szenarien** bauen, die genau diese Lücke testen. 3. **Baseline** ohne Skill messen.
4. **Minimale** Instruktionen schreiben (nur was die Evals bestehen lässt). 5. Iterieren gegen Baseline.
- Eval = `{query, files, expected_behavior[]}`. Ein eigener Eval-Ordner reicht (kein Tool nötig).

## 2) `description` = der Auslöser (entscheidet, ob der Skill je gezogen wird)
Bei Start lädt Claude **nur** `name` + `description` aller Skills. Daraus wählt es. Regeln:
- **Dritte Person, immer.** ✅ „Processes Excel files and generates reports" — ❌ „I can help you…",
  ❌ „You can use this…" (wird in den System-Prompt injiziert; gemischte Sicht stört die Auswahl).
- **Was + Wann.** Muster: *„<macht X>. Use when <Trigger A>, <Trigger B>, oder wenn der User
  <Stichwörter> erwähnt."* Konkrete **Stichwörter** rein (Dateiendungen, Domänenbegriffe, DE **und** EN).
- **Claude *unter*triggert** — formuliere ruhig „pushy": *„Make sure to use this skill whenever the
  user mentions <…>, even if they don't explicitly ask."*
- **Limits:** `name` ≤ 64 Zeichen, nur `a-z0-9-`, keine reservierten Wörter (`claude`,`anthropic`);
  `description` ≤ 1024 Zeichen. **Name in Gerund-Form**: `processing-pdfs`, `analyzing-spreadsheets`
  (nicht `helper`/`utils`/`tools`).

## 3) Knapp halten — jeder Token im SKILL.md kostet dauerhaft
> „The context window is a public good." Sobald der Skill geladen ist, bleibt sein Text im Kontext.
- **Default-Annahme: Claude ist schon schlau.** Pro Absatz fragen: *„Weiß Claude das nicht ohnehin?
  Rechtfertigt das seinen Token-Preis?"* (Bsp: nicht erklären, was ein PDF ist.)
- **SKILL.md-Body < 500 Zeilen.** Drüber → in Dateien splitten (Progressive Disclosure, §4).
- **Eine Default-Lösung statt Options-Menü:** ❌ „nutze pypdf ODER pdfplumber ODER PyMuPDF ODER…"
  ✅ „Nutze pdfplumber. (Für gescannte PDFs: pdf2image+pytesseract.)"
- **Konsistente Begriffe** (immer „field", nicht mal „box"/„element"). **Keine Datums-Fallen**
  („nach August 2025…") → stattdessen `## Alte Muster`-Sektion.

## 4) Progressive Disclosure — Struktur, die nur lädt was gebraucht wird
```
skill/
  SKILL.md            # Übersicht + Trigger; verweist auf den Rest (wie ein Inhaltsverzeichnis)
  reference/<domain>.md   # nach Domäne getrennt → bei „Sales"-Frage lädt nur sales.md
  scripts/*.py        # AUSGEFÜHRT, nicht gelesen → 0 Kontext-Kosten, nur der Output zählt
```
- **Referenzen genau EINE Ebene tief** von SKILL.md (Claude liest verschachtelte Dateien sonst nur
  teilweise per `head`). **Referenzdatei > 100 Zeilen → Inhaltsverzeichnis oben** rein.
- **Große Ressourcen ruhig bündeln** (ganze API-Docs, Datensätze): kosten 0 Token bis gelesen.
- **Vorwärtsslashes** in allen Pfaden, auch unter Windows (`reference/x.md`, nie `reference\x.md`).
- **MCP-Tools im Skill voll qualifizieren:** `ServerName:tool_name` (sonst „tool not found").

## 5) Freiheitsgrade an die Fragilität anpassen (Bridge vs. Field)
- **Schmale Brücke** (fragil, eine richtige Reihenfolge — z. B. DB-Migration, Geld-Buchung):
  **wenig Freiheit** → exakter Befehl, „Do not modify the command."
- **Offenes Feld** (viele gute Wege — z. B. Code-Review): **viel Freiheit** → Richtung geben, Claude wählen lassen.
- Mittel: Pseudocode/Template mit Parametern.

## 6) Wenn der Skill Skripte enthält
- **Lösen statt abschieben:** Fehler im Skript abfangen (FileNotFound → Default anlegen), nicht
  „open(path).read()" und Claude raten lassen.
- **Keine Voodoo-Konstanten:** jeden Wert kommentieren (`REQUEST_TIMEOUT = 30 # slow connections`).
  „If you don't know the right value, how will Claude?"
- **Plan→Validate→Execute** bei riskanten Batch-Ops: erst Plan-Datei (`changes.json`), per Skript
  **validieren**, dann anwenden, dann verifizieren. Validierungs-Skripte **laut & spezifisch**
  („Field 'x' not found. Available: a, b, c").
- Skripte sind **zuverlässiger + token-sparender** als jedes Mal neu generierter Code.

## 7) Custom Tools (über Skill/MCP hinaus) — Design-Regeln
Gilt, wenn du echte Tools definierst (lokal via Skill-Skript, oder MCP):
- **Konsolidieren statt API-Endpunkte spiegeln:** ein `schedule_event` (findet Slot + bucht) schlägt
  drei Tools `list_users`/`list_events`/`create_event`. „More tools don't always lead to better outcomes."
- **Suchen statt Auflisten:** `search_contacts` statt `list_contacts` (Agenten haben wenig Kontext).
- **Eindeutige Parameter-Namen:** `user_id`, nicht `user`. Strikte Schemas (`strict: true` in der API).
- **Sinnvolle Rückgaben:** sprechende IDs/Namen statt UUIDs („significantly improves precision");
  `response_format`-Enum (`concise`/`detailed`) für Token-Kontrolle; Pagination/Filter mit Defaults.
- **Fehlermeldungen handlungsleitend** (kein Traceback): zeigen, wie der korrekte Input aussieht.
- **Namespacing** bei vielen Tools: `asana_search`, `jira_search`, `asana_projects_search`.

## 8) Testen & Anti-Patterns (Checkliste vor „fertig")
- [ ] `description`: dritte Person, spezifisch, Was **und** Wann, Stichwörter (DE+EN).
- [ ] SKILL.md < 500 Zeilen, Referenzen 1 Ebene tief, Vorwärtsslashes.
- [ ] Eine Default-Lösung, konsistente Begriffe, keine Datums-Fallen.
- [ ] Mit **allen Modellen** getestet, die ihn nutzen (Haiku braucht mehr Detail als Opus).
- [ ] An ≥3 echten Fällen getestet (Claude-B-Lauf), Trigger greift, Output stimmt.
- [ ] Skripte: Fehler behandelt, Werte kommentiert, Pakete genannt (`pip install …`).

## 9) Bezug zum Prompt Master
- **Skill-Kandidaten** liefert `/dream` (Muster ≥2× bewährt aus `vault/lessons/`).
- **Bauen** nach §0 (A baut / B testet) = Orchestrator + frischer Subagent; **messen** per `evals.md`.
- **Trigger-Disziplin** (§2) ist exakt dieselbe wie bei unseren `commands/*.md` `description`-Feldern.
- Out of Scope (bewusst): **Agent SDK** (eigenständige Agenten außerhalb Claude Code) und
  **Plugins** (Paketierung) — siehe `power-features.md` §12, erst beim Teilen/Skalieren relevant.
