# Selbstverbesserung des Prompt Masters (Meta-Loop)

> Das System lehrt seinen erzeugten Projekten Lessons-Learned, Hill-Climbing und `/dream`. **Diese
> Datei wendet dasselbe auf das Werkzeug selbst an.** Ohne sie startet jeder Scaffolding-Lauf bei null.
> Gedächtnis liegt im **Meta-Vault** (`meta/`); ausgelöst wird es über **`/retro`** + den Smoke-Test.

## Die drei Signalquellen — woher der Prompt Master „weiß", was lief
Unterschiedlich stark; bewusst kombinieren:

1. **Selbst-Retro (subjektiv, sofort).** Während eines Laufs *registriere* ich Reibung, schreibe sie
   aber nur bei **Trigger** auf (`/retro`). Typische Marker:
   - User musste eine Frage **2× beantworten** → Interview-Frage war schlecht (→ `area: intake`).
   - User **wies die Spec zurück** → Zusammenfassung traf nicht (→ `intake`).
   - Ein **Platzhalter `{{…}}`** passte nicht zum Projekttyp (→ `templates`).
   - Zielordner-/Phasen-Logik fühlte sich **umständlich** an (→ `scaffold`).
2. **User-Feedback (stärkstes direktes Signal).** Explizite Aussagen („das war umständlich") wörtlich
   in die Lesson übernehmen.
3. **Smoke-Test (objektiv, sofort) + verzögerte Realität.** Der Smoke-Test (unten) misst objektiv, ob
   das erzeugte Setup *funktioniert*. Das **beste** Signal — lief das Projekt im Zielordner über
   Wochen gut? — sehe ich normalerweise nie (andere Session, anderer Ordner). Gegenmittel:
   **beim nächsten Start kurz nachfragen** „Hast du schon mit mir gebaut — wie lief's?" und die
   Antwort als Lesson sichern.

> Faustregel: Bauchgefühl (Retro) + objektiv (Smoke-Test) + verzögerte Realität (Nachfrage).

## Smoke-Test des erzeugten Projekts (#3 — „Claude B testet")
Direkt **nach Phase 3, vor der Übergabe** an den User. Anwendung der offiziellen Methode
„Claude A baut / Claude B testet" (`references/tool-skill-authoring.md` §0) auf den **eigenen Output**.

- **Frischer Subagent** (kein Scaffolding-Kontext), **read-only** (`tools: Read, Grep, Glob, Bash`),
  bekommt nur den **Zielordner-Pfad** + diesen Auftrag. Prüft:
  1. **Vollständigkeit:** Liegen alle erwarteten Dateien? (`CLAUDE.md`, `spec.md`, `PLAN.md`,
     `.claude/settings.json`, `.claude/commands/*`, `.claude/agents/*`, `vault/`, `.gitignore`.)
  2. **Keine Leichen:** **kein verbliebener `{{…}}`-Platzhalter** irgendwo
     (`grep -rn "{{" <zielordner>` muss leer sein) — der häufigste Übergabe-Fehler.
  3. **Konsistenz:** Verweist die `CLAUDE.md` nur auf real existierende Dateien/Commands? Stimmt der
     `{{VERIFY_BEFEHL}}` mit dem Projekttyp überein? Ist `git` initialisiert + erster Commit da?
  4. **Trockenlauf `/next`:** Den `/next`-Command **lesen** und durchdenken: Findet er den nächsten
     `[ ]`-Schritt in `PLAN.md`? Ist das Gate ausführbar?
  5. **MCP-Abhängigkeit:** Braucht die Pipeline ein MCP (z. B. Art via PixelLab)? Dann muss es —
     **nach User-Zustimmung** (Consent zuerst, s. `phase-1-scaffold.md` §6) — entweder im Zielordner
     verdrahtet sein (`.mcp.json`, `${ENV}`-Token, **gitignored**) **oder** als klares TODO in `PLAN.md`
     stehen. Kein inline-Token in git-getrackten Dateien.
- **Rückgabe-Vertrag** (wie alle Subagenten): **Geprüft · Befunde (Datei:Zeile) · Verdict (PASS/FAIL)
  · Offenes**. Erst Befunde, dann Verdict (autoregressiv, `references/evals.md` §2).
- **FAIL** → vor der Übergabe fixen, dann erneut. Jeder echte Fund → eine Meta-Lesson (`area`
  passend), denn er deutet auf eine Schwäche in `templates/` oder dem Scaffold-Ablauf.

## Ablauf im Lauf (wo die Loop eingehängt ist)
- **Phase 0 Start:** `meta/index.md` lesen → die zur kommenden Arbeit passenden `area`-Lessons sichten
  (nicht den ganzen Ordner). Hat der User schon gebaut: verzögerte Nachfrage stellen.
- **Übergabe (nach Phase 3):** Smoke-Test laufen lassen → Befunde fixen.
- **Sitzungsende:** **`/retro`** → Lessons + Log + Index; Sofort-Fixes an `references/`/`templates/` anbieten.

## Promotion: von der Lesson zur gebauten Verbesserung
Eine Meta-Lesson ist nur ein **Merkzettel**. Sobald ein Muster **≥2×** auftrat und sich bewährt:
**fest in `references/` oder `templates/` einbauen** (eine Frage umformulieren, einen Platzhalter
fixen, einen Schritt ergänzen) → dann braucht's die Lesson nicht mehr. In `meta/index.md` unter
„Eingebaute Verbesserungen" vermerken. **Das ist der eigentliche Selbstverbesserungs-Effekt** — der
Prompt Master wird nicht nur erinnerungsreicher, sondern **strukturell besser**. `/dream` über `meta/`
schlägt solche Promotions vor und prüft Staleness gegen den aktuellen Stand der Methodik-Dateien.
