---
area: general
tags: [modelle, effort, preise, features, verfallsdatum, recherche, abo-vs-api, selbstpflege]
---

# Meta-Lesson: Zeitgebundene Fakten (Modelle/Preise/Features) stempeln & periodisch re-recherchieren

- **Datum:** 2026-07-03
- **Lauf:** Selbst-Update
- **Signalquelle:** Recherche (claude-api-Skill + claude-code-guide-Agent, Stand v2.1.198)

## Was passierte
Mehrere Methodik-Aussagen waren nach ~1 Monat **falsch**: „`xhigh` meiden (Verbrauch)" → xhigh ist
inzwischen offiziell für Coding/Agentic empfohlen und Claude-Code-Default auf Pro/Max. „Sonnet =
`claude-sonnet-4-6` für Routine" → Sonnet 5 erreicht nahezu Opus-Coding-Qualität und verschiebt die
ganze Delegations-Schwelle. Neue Features (Dynamic Workflows/`ultracode`, `/code-review ultra`,
Background-Sessions, Nested Subagents, `maxTurns`-Bug) fehlten komplett.

## Ursache
Modell-/Feature-Wissen hat ein **Verfallsdatum von Wochen**, meine `references/` sind aber als
zeitlose Regeln formuliert. Ohne Verifikationsdatum ist nicht erkennbar, welche Aussage frisch und
welche Altbestand ist — und es gibt keinen eingebauten Anlass zur Re-Recherche.

## Zusätzliche Erkenntnis: Abrechnungsmodell gehört ins Routing
Der User fährt das **Abo-Modell**. Fable 5 ist dort nur befristet enthalten (ab ~2026-07-07 nur
API-Kosten) — eine rein fähigkeitsbasierte Empfehlung („nimm das stärkste Modell") wäre für ihn
falsch gewesen. Modell-Routing-Empfehlungen müssen **zum Abrechnungsmodell des Users passen**
(Abo: Opus 4.8 + Sonnet 5 + Haiku dauerhaft; Fable 5 nur ad hoc solange verfügbar, nie in
Agent-Frontmatter/Projekt-Routing verdrahten).

## Künftig besser (konkrete Regel)
1. Zeitgebundene Aussagen (Modell-IDs, Preise, Effort-Empfehlungen, Feature-Verfügbarkeit) immer
   mit **„verifiziert JJJJ-MM-TT"** stempeln — steht schon im Titel von `power-features.md`, jetzt
   auch in `capability-rubric.md` konsequent.
2. **Re-Recherche-Anlass:** wenn der letzte Verifikationsstempel > ~4–6 Wochen alt ist oder eine
   neue Modellfamilie erscheint → claude-api-Skill (Modelle/Preise, nie aus dem Gedächtnis) +
   claude-code-guide-Agent (Harness-Features) laufen lassen, dann references aktualisieren.
3. Bei Modell-Empfehlungen immer fragen/wissen: **Abo oder API-Abrechnung?** — und nur Modelle
   fest verdrahten, die im Modell des Users dauerhaft verfügbar sind.

Verknüpft: [[index]] · [[kopierte-engine-auf-festen-seed-pruefen]]

## Status 2026-09-07 — ✅ eingebaut + Korrektur
Zweites Vorkommen (Selbst-Update 2026-09-07) → als fester Ablauf in `references/self-improvement.md`
§„Selbst-Update-Lauf" promotet. **Korrektur zum Abschnitt „Abrechnungsmodell":** Fable ist im Abo **nicht**
befristet — Max: bis 50 % des Wochenlimits enthalten, Pro: nur gegen Usage-Credits (support.claude.com
„Claude Fable models on your plan", verifiziert 2026-09-07). Die Regel „nicht verdrahten" bleibt, der Grund
ist jetzt Budget, nicht Wegfall. Siehe [[plan-gate-vor-feature-einbau-pruefen]].
