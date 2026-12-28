---
area: scaffold
tags: [datenschutz, gitignore, testdaten, beispieldaten, anlieferung, root-dateien, nachpruefung]
---

# Meta-Lesson: Anlieferungs-Zone gitignoren + Herkunft von Beispieldaten im Intake klären

- **Datum:** 2026-07-02
- **Lauf:** Nachprüfung eines Datenwerkzeugs, ~1 Woche nach Übergabe
- **Signalquelle:** Nachprüfung (Repo-Hygiene-Check)

## Was passierte
Das Scaffold hatte die **bekannten** sensiblen Orte sauber geschützt (`SCHLUESSEL.json` deny+gitignore,
`output/` inkl. Roh-Uploads, `konfig/`). Trotzdem fanden sich eine Woche später zwei Lücken:
1. Eine **lose Tabelle im Projekt-Root**, untracked und von keiner
   gitignore-Regel abgedeckt — ein `git add .` (pauschal allowlisted) hätte sie committet.
2. **Beispieldateien in `testdaten/` waren im lokalen Git getrackt** — von Hand anonymisierte
   Werte, aber mit realistischer Struktur. Solche Dateien gehören nicht in die Versionierung.

## Ursache
Ich schütze beim Scaffold nur die Orte, die **ich** anlege — aber nicht das, was der **User später
lose ins Projekt wirft** (Root ist der natürliche Ablageort) oder beim Scaffold **mitbringt**
(„Testdaten" aus Schwesterprojekten). Die Herkunft/Sensibilität mitgebrachter Beispieldaten habe ich
nie explizit gefragt; auch anonymisierte Daten können sensibel sein.

## Künftig besser (konkrete Regel)
Bei Datenschutz-Projekten (und generell bei „Gehirn um Bestand"):
1. **Herkunftsfrage im Intake:** Sind mitgebrachte Test-/Beispieldaten echt, nachempfunden oder rein
   synthetisch? Default bei „echt/nachempfunden": **nicht tracken** (`testdaten/` in gitignore),
   Dateien bleiben auf der Platte.
2. **Anlieferungs-Zone abdecken:** gitignore so schreiben, dass auch **lose Dateien im Root**
   (`/*.xlsx`, `/*.csv`, je nach Domäne) nicht versehentlich committet werden können — der User legt
   Dateien dort ab, nicht in den vorgesehenen Ordnern.
3. **Nachprüfung lohnt:** ~1 Woche nach Übergabe einmal Repo-Hygiene checken (untracked Sensibles,
   getrackte Datendateien) — reale Nutzung erzeugt Ablagemuster, die das Scaffold nicht vorhersah.

Verknüpft: [[index]] · [[ki-auf-sensiblen-daten-profil-statt-rohdaten]] · [[lokal-only-kein-git-modus]] · [[gehirn-um-sensiblen-privatdaten-bestand]]
