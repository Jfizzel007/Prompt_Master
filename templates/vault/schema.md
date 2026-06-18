# Schema — Seitentypen im Vault

Welche Arten von Notizen es gibt und wie sie aufgebaut sind. Querverlinken mit `[[...]]`.

- **decision** (`decisions/`) — eine Entscheidung. Felder: Kontext · Optionen · Wahl · Begründung · Datum.
- **lesson** (`lessons/`) — eine Erkenntnis. Frontmatter: `area:` (Bereich/Rolle) + `tags:`. Felder: Problem · Ursache · Lösung · Künftig vermeiden · Datum · Gilt-für.
- **entity** (`entities/`) — ein Ding im Projekt (Feature, System, Modul, Charakter …). Felder: Was · Rolle · Verknüpfungen.
- **concept** (`concepts/`) — ein wiederkehrendes Konzept/Pattern. Felder: Definition · Anwendung im Projekt.
- **source** (`sources/`) — externe Referenz (Link, Vergleichsspiel, Bild, Doku). Felder: Quelle · Kernpunkte · Relevanz.

Konvention: Dateinamen kebab-case slug. Jede Seite oben mit H1-Titel.

**Skopierung (wichtig):** Lessons/Regeln werden über `area:`/`tags:` einem **Bereich/einer Rolle**
zugeordnet. Beim Arbeiten zieht der Orchestrator **nur die relevanten** (passend zum aktuellen Task),
nicht den ganzen Ordner. So sieht z. B. der „rendering"-Agent keine „engine"-Lessons.
