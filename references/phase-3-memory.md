# Phase 3 — Memory: Obsidian-Vault & Lessons-Learned

**Ziel:** Langes Gedächtnis aufbauen — als **Obsidian-kompatibler Markdown-Vault** im Projekt.
Claude liest/schreibt ihn als simple Dateien (kein MCP nötig). Später optional mit **llm_wiki**
anreichern (zeigt auf denselben Ordner).

## Vault anlegen
- Kopiere `templates/vault/` nach `<projekt>/vault/`.
- Fülle `purpose.md` (Projektziel/Scope) und `index.md` (Inhaltskatalog) mit Projektinfos.
- Sag dem User, er soll diesen Ordner in **Obsidian als neuen Vault öffnen**
  ("Open folder as vault" → `<projekt>/vault`). So bleibt er getrennt von bestehenden Vaults.

## Struktur (Obsidian-konform, mit Wikilinks `[[...]]`)
```
vault/
  purpose.md        # Ziel, Scope, Erfolgskriterien des Projekts
  schema.md         # welche Seitentypen es gibt (entity/concept/decision/lesson/source)
  index.md          # Katalog/Einstiegspunkt, verlinkt die wichtigsten Seiten
  log.md            # chronologisches Arbeitsprotokoll (kurze Einträge)
  decisions/        # ADRs — eine Entscheidung pro Datei (Kontext, Optionen, Wahl, Begründung)
  lessons/          # Lessons Learned — eine Erkenntnis pro Datei
  entities/         # Dinge im Projekt (Features, Systeme, Charaktere, Module …)
  concepts/         # wiederkehrende Konzepte/Patterns
  sources/          # externe Referenzen (Links, Bilder-Notizen, Vergleichsspiele)
```

## Wann was geschrieben wird (während des ganzen Projekts)
- **Nach einer Entscheidung** → `decisions/<slug>.md` (Template-Stil: Kontext · Optionen · Wahl · Warum).
- **Nach einem gelösten Problem / Fehlerfix / Aha-Moment** → `lessons/<slug>.md` mit `area:`/`tags:`
  (Problem · Ursache · Lösung · Wie künftig vermeiden · **Gilt-für**). Besonders nach **Gate-Fails/Eskalationen**.
  Bequem per **`/lesson <text>`** (Command liegt im Projekt).
- **Neues wichtiges Element** → `entities/` bzw. `concepts/`.
- **Externe Referenz** (Vergleichsspiel, Doku, Bild) → `sources/`.
- **Kurzprotokoll** je Arbeitsabschnitt → ein Eintrag in `log.md`; Sitzungsende → **`/handover`**.
- Querverlinken mit `[[...]]`; `index.md` aktuell halten.
- **Schreib-Prinzip (V5):** Man kann schwer vorhersagen, was eine künftige Session braucht → beim
  Schreiben **lieber ein Detail zu viel** (Datum, Pfade, Befehle, IDs, Fehlermeldungen wörtlich).
  Aufräumen ist `/dream`s Job, nicht der des Schreibenden.

## Wissensbasis für belastbaren/kundengerichteten Output (Beleg-Pflicht + Seed)
Speist der Vault **kundengerichteten/belastbaren** Output (Fach-/Domänenwissen, das in Kundenartefakte
fließt — z. B. Technik/Recht/Finanzen), darf das Scaffolding **kein Wissen erfinden**. Regel
(ergänzt die Härtegrad-Lesson `meta/lessons/agent-haertegrad-nach-zweck.md`, „hart=kundengerichtet"):
- **Beleg-Pflicht je Wissensseite:** jede Fachaussage **mit Quelle** ODER ausdrücklich als *unsicher*
  markiert; Unbelegtes fließt **nicht** in den Kunden-Output.
- **Seed ehrlich kennzeichnen:** nur mündlich/vom Team genanntes Wissen mit **`Status: Seed`** + Datum
  anlegen — nie als Fakt ausgeben. Lieber „unsicher" als eine plausible Erfindung.
- **Belegtheits-Check im Gate:** der `reviewer` setzt **unbelegte** Behauptungen auf **FAIL**.
- **On-Demand-Recherche-Command** (z. B. `/branche`, `/system`), der Seeds recherchiert, belegt und den
  Status auf `belegt` hebt.
(Meta-Lesson: `meta/lessons/fachwissen-seed-ehrlich-markieren.md`.)

## Lessons-Learned-Disziplin (das "besser werdende" Gedächtnis)
- Anthropics Fable-Leitfaden bestätigt das Muster: Modelle arbeiten „notably better" mit einer
  Lessons-Ablage — **eine Lesson pro Datei, Einzeiler oben**, Korrekturen *und* bestätigte Wege samt
  Warum; nichts doppeln, was Repo/Chat schon festhält; Falsches löschen. Genau das ist `vault/lessons/`.
- Lessons konkret & wiederverwendbar formulieren — keine Romane. **Immer `area:` setzen** (Bereich/Rolle).
- Wiederkehrende, bewährte Muster sind Kandidaten für ein **eigenes Skill** (Skill-Selbstbau, siehe
  README "Skill-Finder/Smith") — aber nur, wenn es sich mehrfach lohnt.
- Bei SessionStart `index.md` + neueste `decisions/` sichten und **nur die `area`-relevanten Lessons**
  einlesen — nicht den ganzen `lessons/`-Ordner.

## Kontext-Hygiene: Lessons/Regeln skopen & selektiv abrufen (wichtig!)
Verhindert den häufigen Fehler „**jeder Agent liest alle Regeln/Lessons**" → Kontext-Verschmutzung,
widersprüchliche Vorgaben, schlechtere Ergebnisse.
- **Zuordnung:** projektweite Regeln → Projekt-`CLAUDE.md`. **Rollen-spezifische** Regeln → die
  jeweilige `.claude/agents/<name>.md`. Lessons → `vault/lessons/` mit `area:`.
- **Selektiv ziehen:** Der Orchestrator gibt einem Subagenten **nur** die zu seiner Rolle/seinem Task
  passenden Lessons/Regeln mit — **niemals** den ganzen Vault, alle Lessons oder die ganze Historie.
- Faustregel: pro Task fragen „**Welche `area` ist betroffen?**" → nur diese Lessons/Regeln laden.
- **Nativ skopen, wo es Pfade gibt:** Bereichs-Konventionen als `.claude/rules/<thema>.md` mit
  `paths:`-Frontmatter — der Harness lädt sie nur beim Arbeiten an passenden Dateien
  (`references/power-features.md` §4b). Lessons bleiben im Vault (menschenlesbar, versioniert).
- **Auto-Memory** der Hauptsession (`~/.claude/projects/<projekt>/memory/`, machine-local) und
  `memory:`-Frontmatter für Agenten sind **kein Ersatz** für den Vault: nicht im Repo, nicht von `/lesson`/
  `/dream` gepflegt. Dem User bei der Übergabe nennen (`/memory` zeigt, was Claude sich selbst merkt).
- **Auto-Promote bei Volumen:** sammeln sich in einer `area` viele Lessons (Richtwert **> 8–10**),
  in einen Unterordner **`lessons/<area>/`** aufteilen → dann per **Pfad** skopen (nur diesen Ordner
  lesen, kein „grep alles"). Klein/mittel: flach + `area:`-Frontmatter genügt. (Sehr viel Volumen →
  später llm_wiki-Suche.) Hinweis: auch **Agenten** lassen sich in Unterordnern organisieren
  (`.claude/agents/review/` …) — Claude Code scannt rekursiv.

## Dreaming eingebaut: `/dream` (Vault-Pflege als wiederkehrender Job)
Das Pendant zu Anthropics „Dreaming" (V5) läuft hier **lokal als Command** (`.claude/commands/dream.md`):
- **Was es tut:** dedupliziert/merged Lessons, prüft **Staleness** gegen den Code-Stand, reichert
  Einträge mit fehlenden Details an, sortiert `area`-Hygiene, baut `index.md` neu (**Slug + Einzeiler**
  je Seite — künftige Sessions lesen den Index statt breitem grep), nennt **Skill-Kandidaten**
  (Muster ≥2× bewährt → Skill-Smith).
- **Non-destruktiv:** erst Änderungsplan (Diff-artig) zeigen, erst nach OK anwenden — wie das
  Original (Output-Store + Human-Review).
- **Rhythmus:** alle ~10 Arbeitssessions oder bei spürbarem Wildwuchs. Dem User bei der Übergabe nennen.
- **Drei Schichten** (wie V5): Session (ephemer) → `vault/` (verbindet Sessions) → `/dream`
  (organisiert & verbessert über Zeit — Memory bleibt beherrschbar).

## Später: llm_wiki-Anreicherung (optional, nicht jetzt)
Wenn der Vault genug Substanz hat:
- llm_wiki-Desktop-App auf **denselben** `vault/`-Ordner zeigen lassen.
- llm_wiki ergänzt Knowledge-Graph, semantische Suche, Deep Research und bietet einen **MCP-Server**,
  über den Claude Code den Vault semantisch abfragen kann.
- Erst sinnvoll bei großem Volumen — bis dahin reicht `/dream` + Index.
- Format bleibt identisch (Obsidian-Markdown), daher kein Umbau nötig.

## Output Phase 3
Vault steht im Zielprojekt, ist befüllbar und in Obsidian öffenbar. **Danach NICHT selbst
weiterbauen** — weiter zum **Abschluss & Übergabe** (siehe Prompt-Master-`CLAUDE.md`): Setup
zusammenfassen und an den Zielordner übergeben. Das Umsetzen des `PLAN.md` (mit Phase-2-Gates +
Decisions/Lessons in den Vault) passiert in der **neuen Session im Zielordner**.
