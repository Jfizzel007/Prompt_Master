---
description: Lesson Learned strukturiert in vault/lessons/ festhalten (mit area-Scoping und Index-Update).
argument-hint: <kurze Beschreibung der Erkenntnis>
---

Lege eine Lesson zu „$ARGUMENTS" an (fehlt die Beschreibung: nimm die jüngste gelöste
Schwierigkeit dieser Session).

1. **Datei:** `vault/lessons/<kebab-slug>.md` mit Frontmatter `area:` (Bereich/Rolle — ohne `area`
   findet die Lesson später niemand, weil Sessions nur `area`-relevante Lessons laden) und `tags:`. Struktur: **Problem · Ursache · Lösung · Wie künftig vermeiden · Gilt für**.
2. **Konkret & wiederverwendbar** formulieren (Befehle, Pfade, Fehlermeldungen wörtlich) —
   lieber ein Detail zu viel als zu wenig; `/dream` räumt später auf.
3. **Verlinken:** `[[…]]`-Links zu verwandten Seiten; `vault/index.md` ergänzen (Slug + Einzeiler).
4. **Promotion prüfen:** Ist dasselbe Muster nun ≥2× aufgetreten und bewährt? → Vorschlagen, es
   per Skill-Smith (CLAUDE.md „Tools & Skills") zu einem Skill zu destillieren.
