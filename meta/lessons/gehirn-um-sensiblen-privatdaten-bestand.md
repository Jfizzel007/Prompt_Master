---
area: scaffold
tags: [gehirn-um-bestand, sensible-daten, pii-trennung, haertegrad, faktentreue-gate, disclaimer]
---

# Meta-Lesson: Gehirn um sensiblen PRIVATdaten-Bestand — akte/vault-Trennung, hybrider Härtegrad, Faktentreue-Gate

- **Datum:** 2026-06-29
- **Lauf:** Privatarchiv (persönliche Unterlagen, lokal)
- **Signalquelle:** Selbst-Retro (Erfolg → Methodik)

## Was passierte
Erstmals „Gehirn um Bestand" **nicht um Code/Office-Dateien**, sondern um **sensible persönliche
Unterlagen**. Drei Muster trugen den Lauf und sind wiederverwendbar:
1. **PII-Trennung im Layout:** `akte/` = Fakten über die Person (sensibel) · `vault/evidenz/` =
   **allgemeines** Fachwissen (**PII-frei**, verweist nur per Marker auf die Akte).
   Das hält die Datenschutz-Linie strukturell sauber (Web-Recherche speist nur `evidenz/`).
2. **Hybrider Härtegrad:** intern/explorativ → **weicher Analyst** (mutige Hypothesen, widerspricht,
   **kein Dauer-Disclaimer** — nur einmaliger Rahmen). ABER: bei hohem Sachschaden durch Fehler bleibt
   der **Belegtheits-Guardrail hart**: nichts erfinden, jede Aussage etikettiert
   (`gesichert`/`Hypothese`/`unsicher`), jeder Wert quell-rückführbar. „Intern/explorativ"
   heißt also **nicht automatisch alles weich**.
3. **Faktentreue-Gate statt Build:** Verify = `tools/faktencheck.py` (deterministisch: Platzhalter-Scan,
   Belegpflicht für Fachaussagen, Quell-Referenz je Wert) + `faktentreue-gutachter` (prüft Werte gegen die
   Quelldokumente). „Code verifiziert, KI urteilt" auf Privatdaten.
Probe bewiesen: eingeschleuster unbelegter Satz + Platzhalter → Gate FAIL; sauber → PASS.

## Ursache
Die Methodik kannte „Gehirn um Bestand" nur für **Code/Office** (`gehirn-um-bestehende-pipeline-scaffold`,
`integritaets-gate-fuer-office-binaer-bestand`) und Härtegrad als **kundengerichtet=hart vs.
intern=weich** (`agent-haertegrad-nach-zweck`). Der Fall **sensible Privatdaten**
mit dem Spannungsfeld „weicher Ton, aber harte Belegtheit" + PII-Layout-Trennung war nicht abgedeckt.

## Künftig besser (konkrete Regel)
Bei „Gehirn um **sensiblen Privatdaten-Bestand**" (z. B. Verträge, Recht, Finanzen):
- **Layout trennt PII von Wissen:** `akte/` (Person, sensibel) ↔ `vault/evidenz/` (allgemein, PII-frei);
  Web-Recherche **nur PII-frei** und nur ins Wissens-Teil.
- **Härtegrad bewusst hybrid:** weicher, streitbarer Analyst + **kein Dauer-Disclaimer** (einmaliger
  Rahmen in CLAUDE.md) — aber **Belegtheits-Guardrail hart** wegen Sachschaden-Risiko (verweist auf
  [[fachwissen-seed-ehrlich-markieren]]). Etiketten `gesichert/Hypothese/unsicher` erzwingen.
- **Faktentreue-Gate** (deterministisch + Roh-Quellen-Review) als Verify; `_rohdaten/` immutabel.
→ Erweitert [[agent-haertegrad-nach-zweck]] um die Nuance „intern/explorativ ≠ automatisch alles weich".

Verknüpft: [[index]] · [[gehirn-um-bestehende-pipeline-scaffold]] · [[agent-haertegrad-nach-zweck]] ·
[[ki-auf-sensiblen-daten-profil-statt-rohdaten]] · [[fachwissen-seed-ehrlich-markieren]] · [[lokal-only-kein-git-modus]]
