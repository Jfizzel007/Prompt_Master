---
description: Retro des Prompt-Master-Laufs — Reibung/Erfolge des Scaffoldings in den Meta-Vault schreiben, damit der nächste Lauf besser wird.
argument-hint: (optional) Stichwort zum Fokus
---

Führe die **Selbst-Retro** dieses Scaffolding-Laufs aus (Methodik: `references/self-improvement.md`).
Ziel: Der Prompt Master lernt aus **diesem** Lauf für den nächsten — non-destruktiv, erst zeigen.

1. **Signale sammeln** (aus diesem Gespräch, nicht raten):
   - **Selbst-Retro:** Wo gab es Reibung? (User musste etwas 2× erklären · Spec abgelehnt · Platzhalter
     passte nicht · Zielordner-Logik umständlich · eine Phase fühlte sich zäh an.)
   - **User-Feedback:** Explizite Kritik/Lob im Verlauf? Sinngemäß festhalten, nicht wörtlich.
   - **Smoke-Test:** Falls in der Übergabe gelaufen (`references/self-improvement.md` §Smoke-Test) —
     was fand er? (stray `{{…}}`, fehlende Datei, Command bricht.)
2. **Was lief gut** kurz festhalten (damit Bewährtes nicht versehentlich „verbessert" wird).
3. **Lessons schreiben:** je Erkenntnis eine Datei `meta/lessons/<kebab-slug>.md` aus
   `meta/lessons/_template.md` — mit `area:` (intake/scaffold/orchestration/memory/templates/handover/
   general) und **Signalquelle**. Konkret formulieren (welche Datei in `references/`/`templates/` war schuld?).
   **Dieses Repo ist öffentlich:** keine Klarnamen, Pfade, Zugangsdaten oder Details aus privaten bzw.
   Kundenprojekten — Projekte nur allgemein benennen.
4. **Sofort-Fix anbieten:** Ist die Ursache eine klare Schwäche in `references/` oder `templates/`?
   → dem User vorschlagen, sie **jetzt fest einzubauen** (dann ist es kein „Merken" mehr). Erst nach OK ändern.
5. **Index + Log:** `meta/index.md` ergänzen (Slug + Einzeiler je Lesson); ein Eintrag in `meta/log.md`
   (Datum · neutrale Projektbezeichnung/Typ · Gut · Reibung · Lessons-Slugs) — kein Zielordner, kein Pfad.
6. **Promotion prüfen:** Trat dasselbe Muster nun ≥2× auf? → vorschlagen, es fest in die Methodik
   (references/templates) zu ziehen und die Einzel-Lessons in `index.md` als „eingebaut" zu markieren.
