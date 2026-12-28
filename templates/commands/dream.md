---
description: Vault-Pflege („lokales Dreaming") — deduplizieren, anreichern, Staleness prüfen, Index neu bauen, Skill-Kandidaten finden.
---

Du führst den **Dreaming-Job** über `vault/` aus (Vorbild: Anthropic Memory+Dreaming, V5).
**Non-destruktiv arbeiten: erst Plan zeigen, dann nach Bestätigung ändern.**

1. **Bestandsaufnahme:** Alle Vault-Dateien sichten (`lessons/`, `decisions/`, `entities/`,
   `concepts/`, `sources/`, `log.md`) + `git log --oneline -30` für Kontext
   (Projekt ohne Git: `log.md` genügt).
2. **Analyse — sammle als Änderungsplan:**
   - **Duplikate/Überschneidungen** (zusammenführen, Redirects via `[[…]]`)
   - **Staleness:** Widerspricht eine Lesson/Decision dem heutigen Code-Stand? (stichprobenartig
     gegen den Code prüfen, nicht raten)
   - **Anreichern:** fehlende Details ergänzen, die künftige Sessions brauchen (Datum, Pfade,
     Befehle, IDs) — aus log.md/Git rekonstruierbar
   - **area-Hygiene:** fehlende `area:`-Frontmatter; >8–10 Lessons je area → Unterordner `lessons/<area>/`
   - **Skill-Kandidaten:** Muster, die ≥2× erfolgreich waren → Skill-Promotion vorschlagen
3. **Plan zeigen** (Diff-artig: was wird zusammengeführt/geändert/gelöscht) → **auf OK warten**.
4. **Anwenden** + `index.md` neu aufbauen: je Seite **Slug + Einzeiler**, nach Themen gruppiert —
   künftige Sessions lesen den Index statt breitem grep.
5. **Bericht:** Was bereinigt/angereichert · offene Skill-Kandidaten · empfohlener Rhythmus
   (alle ~10 Arbeitssessions oder bei spürbarem Wildwuchs).
