---
area: scaffold
tags: [wiederverwendung, kopieren, schwesterprojekt, smoke-test, agents, domaene]
---

# Meta-Lesson: Aus einem Schwesterprojekt kopierte Bausteine an die neue Domäne anpassen

- **Datum:** 2026-06-27
- **Lauf:** Datencheck-Pipeline (Schwesterprojekt zum Checklisten-Werkzeug)
- **Signalquelle:** Smoke-Test

## Was passierte
Um schnell zu sein, habe ich generische Bausteine (`builder.md`, `reviewer.md`, Vault-Templates) aus dem
Schwesterprojekt **kopiert**. Der Smoke-Test fand in `reviewer.md` einen `{{…}}`-Treffer — und beim
Hinsehen war das Symptom eines größeren Problems: die kopierten Agents redeten noch von **Excel/
Farbcodierung** (Domäne des Schwesterprojekts), die in diesem Daten-Pipeline-Projekt **gar nicht
existiert**. Inhaltlich falsche, „domänenfremde Leichen". Erst der Smoke-Test machte es sichtbar; danach
habe ich `builder`/`reviewer` auf die echte Domäne (Mapping-Treue, Datenschutz) umgeschrieben.

## Ursache
Kopieren spart Zeit, überträgt aber **domänenspezifischen Inhalt** mit. Die Methodik sagt „kopiere
Templates/Agents", warnt aber nicht: **kopierte Bausteine müssen an die neue Domäne angepasst werden**,
sonst enthalten sie falsche Befehle/Begriffe (`xlsx_check.py` statt `abgleich_check.py`, „Farbcodierung"
statt „Verknüpfung").

## Künftig besser (konkrete Regel)
Wird aus einem Schwester-/Vorprojekt kopiert (Agents, Commands, Templates): **jeden kopierten Baustein
gezielt durchgehen** und domänenspezifische Begriffe/Befehle/Pfade ersetzen — **bevor** der Smoke-Test
läuft. Im **Smoke-Test** explizit prüfen: „Passen Agents/Commands inhaltlich zu DIESEM Projekt, oder
stehen da noch Begriffe/Tools des Quellprojekts?" (nicht nur `{{…}}`-Grep). Generisch kopierbar sind nur
wirklich domänenneutrale Teile.
→ **Sofort-Fix-Kandidat:** Smoke-Test-Punkt in `references/self-improvement.md` um „kopierte Bausteine
domänenfremd?" ergänzen.

Verknüpft: [[index]] · [[verwandte-faehigkeit-an-domaenengehirn-andocken]]
