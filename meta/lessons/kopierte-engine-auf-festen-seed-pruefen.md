---
area: scaffold
tags: [seed, zufall, anonymisierung, engine-kopie, sicherheit, reproduzierbarkeit, datenschutz]
---

# Meta-Lesson: Kopierte Engines auf feste Seeds / reproduzierbare Transformationen prüfen

- **Datum:** 2026-07-02
- **Lauf:** Verbesserungsrunde an einem Anonymisierungs-Werkzeug
- **Signalquelle:** Code-Review

## Was passierte
Die beim Scaffold aus dem Schwesterprojekt **kopierte, getestete Anonymisierungs-Engine** nutzte
`seed=42` als Default — und der Core rief sie fest mit `seed=42` auf. Damit waren Zeichen-Mapping,
Datums- und Zeit-Offset **reproduzierbar** und die Ausgaben auch ohne den Schlüssel teilweise
rückrechenbar. Das Review fand es. „Getestet" hieß hier: fachlich
korrekt — aber der feste Seed war eine Test-Bequemlichkeit, die unbemerkt zur Produktions-Schwäche
wurde. Fix: Zufalls-Seed (`secrets`) pro Lauf, im lokalen `SCHLUESSEL.json` gespeichert; fester
Seed nur noch als Test-Flag.

## Ursache
Beim „Gehirn um Bestand"-Modus übernehme ich Bestandscode als **vertrauenswürdig, weil getestet** —
und prüfe ihn nicht auf den Unterschied **deterministisch-für-Tests vs. zufällig-für-Produktion**.
Feste Seeds sind in Beispiel-/Testcode allgegenwärtig (42!), und genau deshalb leicht zu übersehen.

## Künftig besser (konkrete Regel)
Wenn ein Scaffold Bestandscode übernimmt, der **Geheimhaltung durch Zufall** erzeugt (Anonymisierung,
Pseudonymisierung, Token/IDs, Verschlüsselungs-nahe Transformationen): einmal gezielt greppen nach
`seed=`, `random.Random(`, `np.random.seed` etc. Fragen: (1) Ist der „Zufall" mit festem Seed für
Außenstehende reproduzierbar? (2) Wo wird der Seed gespeichert, damit der legitime Rückweg erhalten
bleibt? Default fürs Scaffold: **Zufall pro Lauf + Seed in die lokale Schlüssel-/Metadatei**, fester
Seed nur hinter einem Test-Flag. Als Gate-Check: zwei Läufe müssen verschiedene Outputs erzeugen.

Verknüpft: [[index]] · [[gehirn-um-bestehende-pipeline-scaffold]] · [[anlieferungs-zone-und-beispieldaten-herkunft]] · [[ki-auf-sensiblen-daten-profil-statt-rohdaten]]
