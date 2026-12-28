---
area: templates
tags: [prompting, fable-5-1, opus-5, sonnet-5, prompt-audit, reviewer, builder, delegation, selbst-update]
---

# Meta-Lesson: Der API-Skill enthält den Prompting-Leitfaden — Templates danach auditieren, nicht nur Preise ziehen

- **Datum:** 2026-09-08
- **Lauf:** Selbst-Update, zweiter Teil (Prompt-Stil)
- **Signalquelle:** User-Frage + gebündelter `claude-api`-Skill (`shared/model-migration.md` §Behavioral
  shifts, `shared/prompt-audit.md`)

## Was passierte
Der erste Selbst-Update-Durchgang zog aus dem `claude-api`-Skill nur Modelle/Preise. Übersehen: derselbe
Skill dokumentiert **wie Claude 5 promptet werden will** — und meine Templates verstießen an mehreren
Stellen dagegen: Reviewer sollte „nur Korrektheits-Befunde" melden (senkt bei Sonnet 5/Opus 5 den Recall,
weil wörtlich befolgt), `/gate` rief bei jedem Schritt den Reviewer (Über-Verifikation bei Opus 5),
`/next` delegierte jeden mechanischen Schritt (Opus 5 delegiert ohnehin zu viel), Druck-Sprache
(14× WICHTIG/PFLICHT/NIEMALS in der Projekt-CLAUDE.md-Vorlage) und fehlender Scope-/Belege-Absatz.

## Ursache
„Selbst-Update" war als Fakten-Refresh gedacht (Modelle, Features), nicht als Stil-Audit. Prompting-
Wissen altert aber genauso wie Modell-IDs — nur unsichtbarer, weil nichts „falsch" wird, sondern leise
schlechter.

## Künftig besser (konkrete Regel)
1. `references/prompting-claude-5.md` ist die gestempelte Quelle für Prompt-Stil; **vor dem Schreiben**
   von Agents/Commands lesen (Verweis in `CLAUDE.md` Querschnitt).
2. Selbst-Update-Lauf Schritt 7 (`self-improvement.md`): Behavioral-shifts + prompt-audit lesen,
   Referenz aktualisieren, Fossilien-Check über die Templates grep'en.
3. Eingebaut 2026-09-08: Reviewer coverage-first (Schwere/Konfidenz, Verdict nur `GATE`), Builder mit
   Scope- und Belege-Absatz, `/gate` Reviewer nur bei nicht-trivialen Schritten, `/next` Delegations-
   Schwelle + Zweck im Briefing, Projekt-CLAUDE.md-Vorlage im Prompt-Audit-Durchgang (Druck-Sprache raus,
   neuer Abschnitt „Arbeitsweise"), Phase 0 Design-Richtungen mit Hex/Schrift + Anti-Generik.
4. Bewusst **nicht** geändert: Modus C (fremde/schwache Fahrer) behält harte Leitplanken — dort ist
   Druck Code, nicht Prosa (`leitplanken-aus-code-fuer-schwache-fahrer`).

Verknüpft: [[index]] · [[zeitgebundene-methodik-fakten-stempeln]] · [[recherche-agent-prosa-ist-keine-quelle]]
