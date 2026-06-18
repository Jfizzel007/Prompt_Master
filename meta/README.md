# 🧠 Meta-Vault — das Gedächtnis des Prompt Masters über sich selbst

> Hier lernt der **Prompt Master aus seinen eigenen Läufen**. Das ist die Anwendung von Phase 3
> (Memory) + `/dream` **auf das Werkzeug selbst** — nicht auf die erzeugten Projekte.
> Methodik & Signalquellen: `references/self-improvement.md`.

## Warum das existiert
Das System lehrt seinen Kindern Lessons-Learned + Hill-Climbing — betreibt es aber bisher nicht an
sich selbst. Dieser Ordner schließt die Lücke: Jeder Scaffolding-Lauf hinterlässt **Lessons**, die
der nächste Lauf **liest, bevor er beginnt**. So wird der Prompt Master über Läufe **kumulativ besser**.

## Wie es benutzt wird (Lebenszyklus eines Laufs)
1. **Beim Start** (Phase 0): die `area`-relevanten Lessons in `lessons/` sichten → bekannte Fehler
   nicht wiederholen. (Steht in der CLAUDE.md unter „Sofort beim Start".)
2. **Beim Abschluss**: **`/retro`** ausführen → was lief gut/schlecht in diesem Lauf festhalten.
3. **Verzögert**: hat der User schon mal mit dem Prompt Master gebaut, kurz nachfragen „wie lief's
   im Zielordner?" → Antwort als Lesson sichern (das stärkste, weil reale Signal).

## Struktur
```
meta/
  README.md         # dieses Dokument
  index.md          # Katalog: Slug + Einzeiler je Lesson (künftige Läufe lesen DAS, kein breites grep)
  log.md            # chronologisch: ein kurzer Eintrag pro Scaffolding-Lauf
  lessons/          # eine Erkenntnis pro Datei (mit area:-Frontmatter)
    _template.md
```

## `area`-Werte (zum Skopen der Lessons)
`intake` (Phase 0) · `scaffold` (Phase 1) · `orchestration` (Phase 2) · `memory` (Phase 3) ·
`templates` · `handover` · `general`. So lädt ein künftiger Lauf nur die zur aktuellen Phase passenden.

## Pflege
Wächst der Ordner zu, läuft **`/dream`** auch hier (dedupen, Staleness gegen die aktuellen
`references/`/`templates/` prüfen, `index.md` neu bauen). Bewährt sich ein Muster ≥2× → Kandidat,
es **fest in die `references/` oder `templates/` einzubauen** (dann braucht's die Lesson nicht mehr).
