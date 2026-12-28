---
area: scaffold
tags: [werkzeug-agent, bestehender-code, plan, commands, permissions, pipeline]
---

# Meta-Lesson: „Gehirn um bestehende Pipeline" ist ein eigener Scaffold-Modus (nicht Greenfield)

- **Datum:** 2026-06-22
- **Lauf:** Datenprüf-Agent (Werkzeug-Agent um fertige Python-Pipeline, CLI/lokal)
- **Signalquelle:** Selbst-Retro

## Was passierte
Der Auftrag war nicht „baue ein MVP von null", sondern „baue ein **Agenten-Gehirn um eine bereits
fertige, deterministische Pipeline**" (Validator/Brücke/Normalisierer/Anonymisierer existierten und
durften nicht geändert werden; nur `mapping_<quelle>.py` ist offen). Der Standard-Flow
(`phase-1-scaffold.md`, `PLAN.md.template`) ist auf linearen Neubau ausgelegt — vieles passte nicht
1:1: der PLAN ist kein Bau-Plan, sondern Inbetriebnahme + wiederkehrendes Rezept; die „Schritte" sind
domänen-Workflows, keine Code-Tasks.

## Ursache
`references/phase-1-scaffold.md` und `templates/PLAN.md.template` adressieren den Fall „**vorhandene
Codebasis/Tool, um das nur ein Gehirn gebaut wird**" nicht. Es fehlt die Unterscheidung
**Greenfield vs. Gehirn-um-Bestand** und das passende Vorgehen.

## Künftig besser (konkrete Regel)
Im Intake den **Projekt-Modus** bestimmen. Bei **„Gehirn um bestehenden Code/Pipeline":**
1. **PLAN** = „Meilenstein 0 — Inbetriebnahme (vom Scaffold verifiziert `[x]`: Umgebung, Reproduktion,
   Datenschutz)" + **wiederkehrendes Rezept** + erste echte Aufgabe als erster `[ ]`.
   (baut auf [[plan-erledigte-scaffold-schritte-abhaken]] auf)
2. **Domänenspezifische Commands** bauen, die den realen wiederkehrenden Loop abbilden
   (hier: `/neue-quelle`, `/bericht`, `/zweitsicht`) — nicht nur die generischen fünf.
3. **Bestandscode technisch schützen:** „nie ändern"-Dateien via `permissions.deny` (Edit/Write) +
   Rollen-Disziplin-Tabelle in der `CLAUDE.md`; nur das eine erlaubte Stück offen.
4. **Determinismus als Gate:** existierenden Output **byte-identisch reproduzieren** ist ein gültiger,
   billiger Verify (statt Tests neu zu erfinden).
→ **Sofort-Fix-Kandidat:** kurzer Abschnitt „Modus B: Gehirn um bestehenden Code" in `phase-1-scaffold.md`.

Verknüpft: [[index]] · [[plan-erledigte-scaffold-schritte-abhaken]] · [[verify-und-run-helfer-fuer-engine-projekte]]
