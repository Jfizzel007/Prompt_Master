---
area: templates
tags: [staleness, capability-rubrik, xhigh, modell-ids]
---

# Meta-Lesson: Rubrik-Update muss Templates mitziehen (Staleness-Sweep)

- **Datum:** 2026-07-04
- **Lauf:** Import-Werkstatt (Pilot)
- **Signalquelle:** Selbst-Retro (beim Füllen des CLAUDE.md-Templates aufgefallen)

## Was passierte
`references/capability-rubric.md` wurde am 2026-07-02 aktualisiert („xhigh rehabilitiert",
Sonnet 5), aber `templates/project-CLAUDE.md.template` sagt weiterhin **2× „xhigh meiden"**
(§Modell-Routing + §Empfohlene Settings) und nennt im Routing **`claude-sonnet-4-6`**. Der
Scaffold-Lauf musste die frisch erzeugte Projekt-CLAUDE.md von Hand nachkorrigieren — wäre die
Rubrik nicht (per Phase-2-Vorschrift) gelesen worden, hätte das neue Projekt veraltete Regeln geerbt.

## Ursache
Beim Selbst-Update vom 2026-07-03 wurden `references/` + Prompt-Master-CLAUDE.md gepflegt, aber
die **`templates/` nicht mitgesweept** — Templates duplizieren zeitgebundene Modell-Fakten.

## Künftig besser (konkrete Regel)
1. **Sofort-Fix:** `templates/project-CLAUDE.md.template` korrigieren (xhigh-Passagen an Rubrik
   angleichen, `claude-sonnet-4-6` → `claude-sonnet-5`). ✅ **erledigt 2026-07-04** (3 Stellen
   gefixt; Sweep über `templates/` ergab keine weiteren Treffer).
2. **Regel für jedes Modell-/Fakten-Update:** nach Änderung an `references/capability-rubric.md`
   immer `grep -rn "xhigh\|sonnet-4\|opus-4\|haiku-4\|claude-3\|\$[0-9]" templates/` laufen lassen
   und Treffer angleichen (Staleness-Sweep über die Duplikate).
3. Langfristig: zeitgebundene Modell-Fakten in Templates **minimieren** — lieber generisch
   („Sonnet"/„Opus" + Verweis auf Rubrik) als konkrete IDs/Effort-Verbote einbrennen.

2. Vorkommen des Musters „zeitgebundene Fakten veralten still" (nach
[[zeitgebundene-methodik-fakten-stempeln]]) → Kandidat für festen Einbau in die Methodik
(Update-Checkliste in `references/self-improvement.md`).

Verknüpft: [[index]] · [[zeitgebundene-methodik-fakten-stempeln]]

## Status 2026-09-07 — ✅ eingebaut
Sweep-Regel fest in `references/self-improvement.md` §„Selbst-Update-Lauf" Schritt 6 — jetzt über
`references/` **und** `templates/` **und** `CLAUDE.md` (Fund dieses Laufs: „`xhigh` meiden" stand noch in
`skills-and-agents.md` §5, obwohl die Rubrik seit Juli anders sagt). Plus Regel „Templates nur mit
Aliassen, IDs nur gestempelt in Prosa" (`capability-rubric.md` Regel 1).
