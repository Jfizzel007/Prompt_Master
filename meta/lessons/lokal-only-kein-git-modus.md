---
area: scaffold
tags: [git, lokal-only, datenschutz, sensible-daten, settings, commands, plan, versionierung]
---

# Meta-Lesson: „Lokal-only / kein Git" ist ein eigener Scaffold-Modus (Git konsistent entfernen)

- **Datum:** 2026-06-29
- **Lauf:** Privatarchiv (Gehirn um sensiblen Privatdaten-Bestand)
- **Signalquelle:** Selbst-Retro (+ bereits 2026-06-22 Anonymisierungs-Agent „KEIN Git auf User-Wunsch")

## Was passierte
Die Anforderung war explizit **kein Git-Repo** — bei sensiblen
Privatdaten sinnvoll (nichts kann versehentlich committet/gepusht werden). Die gesamte Methodik
ist aber **Git-zentriert**: Golden Rule „Git ab Tag 1", `templates/settings.json.template` allowlistet
`git add/commit`, `templates/PLAN.md.template` + `commands/next.md` + `commands/handover.md` sagen
„committen nach jedem Gate". Ich musste Git **an fünf Stellen konsistent entfernen** und durch eine
**`vault/log.md`-basierte Nachvollziehbarkeit** + unveränderliche `_rohdaten/`-Baseline ersetzen. Das
ist denselben Lauf wie schon beim Anonymisierungs-Agent (2026-06-22) — also **2× aufgetreten**.

## Ursache
`references/phase-1-scaffold.md` Schritt 4b („Git initialisieren — Sicherheitsnetz, nicht optional")
und mehrere Templates setzen Git als **Default ohne Alternative** voraus. Es fehlt der Modus
**„lokal-only / kein Repo"**, der bei sensiblen Privatdaten (z. B. Recht, Finanzen) der richtige
ist — und die Liste der Stellen, die dann **konsistent** angepasst werden müssen (sonst „git-Leichen").

## Künftig besser (konkrete Regel)
Im Intake klären: **Git ja/nein?** Bei sensiblen Privatdaten **lokal-only** anbieten. Wenn kein Git:
Git an **allen** Stellen konsistent entfernen — `settings.json` (keine git-allow), `commands/next.md` +
`handover.md` (Commit → **Log-Eintrag in `vault/log.md`**), `PLAN.md` (kein Commit-Verweis), `CLAUDE.md`
(Abschnitt „Versionierung ohne Git": `vault/log.md` + unveränderliche Roh-Baseline statt Commits).
Optional einmal anbieten: rein-lokales Git (nie gepusht) als Rollback-Netz — Default aber aus.
→ **Sofort-Fix-Kandidat (promotion-reif, 2×):** kurzer „Modus: lokal-only / kein Git" in
`references/phase-1-scaffold.md` Schritt 4b + Hinweis in `settings.json.template` („git-Block entfernen,
wenn lokal-only").

Verknüpft: [[index]] · [[ki-auf-sensiblen-daten-profil-statt-rohdaten]] · [[gehirn-um-sensiblen-privatdaten-bestand]]
