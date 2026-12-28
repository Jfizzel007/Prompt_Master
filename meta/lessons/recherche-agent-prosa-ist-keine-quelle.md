---
area: general
tags: [recherche, judge, fakten, preise, hooks, quellen-hierarchie, selbst-update]
---

# Meta-Lesson: Recherche-Agent-Prosa ist keine Quelle — harte Fakten nur aus Skill/Doku mit URL

- **Datum:** 2026-09-07
- **Lauf:** Selbst-Update
- **Signalquelle:** Judge (zweite Meinung) + gebündelter `claude-api`-Skill

## Was passierte
Der `claude-code-guide`-Rechercheagent lieferte einen umfangreichen, plausibel formatierten Bericht — mit
**drei falschen harten Fakten**: Opus-5-Preis „$15/$75" (real $5/$25), Hook-Events `ToolCall`/`ToolResult`/
`PromptSubmit`/`SessionStop` (existieren nicht; die alten Namen `PreToolUse` … waren korrekt), „`xhigh` ist
Claude-Code-Default" (real `high`). Dazu erfundene Routine-Tageslimits („Pro ~5/Tag"). Der lokale
`claude-api`-Skill und die Doku-Seiten hatten in allen Punkten recht. Ohne Judge wären die Fehler in die
Rubrik gewandert.

## Ursache
Recherche-Agenten mischen gelesene Fakten mit Prior-Wissen und runden Lücken plausibel ab. Formatqualität
(Tabellen, URLs am Ende) täuscht Belegtheit vor; die URL-Liste am Ende belegt nicht die einzelne Zahl.

## Künftig besser (konkrete Regel)
1. **Quellen-Hierarchie:** gebündelter Skill (`claude-api`) > offizielle Doku-Seite (WebFetch, Zitat) >
   Changelog > Agent-Prosa. Preise, Event-/Feld-Namen, Defaults, Plan-Regeln **nie** aus Agent-Prosa übernehmen.
2. Jede harte Zahl/jeder Bezeichner braucht **URL oder lokalen Pfad direkt daneben**, sonst „unverifiziert".
3. **Judge ist Pflicht** vor dem Einbau zeitgebundener Fakten (Opus, `max`, read-only + Web; Rückgabe: erst
   Befunde, dann Verdict). Widersprüche zwischen Quellen explizit als ⚠ an den Judge geben.
4. Eingebaut in `references/self-improvement.md` §Selbst-Update-Lauf Schritte 2 + 4.

Verknüpft: [[index]] · [[zeitgebundene-methodik-fakten-stempeln]] · [[fachwissen-seed-ehrlich-markieren]]
