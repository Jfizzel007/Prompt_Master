---
area: general
tags: [version, harness, claude-code, selbst-update, stempel]
---

# Meta-Lesson: Die Harness-Version steht im Bundle-Pfad, nicht in `claude --version`

- **Datum:** 2026-09-07
- **Lauf:** Selbst-Update
- **Signalquelle:** Selbst-Retro

## Was passierte
`claude --version` im PATH meldete **2.1.168**; die Session lief aber im VS-Code-Extension-Harness mit
Bundle **2.1.258** (sichtbar im Pfad `…/bundled-skills/2.1.258/…` des `claude-api`-Skills). Neuester Release
laut Changelog: 2.1.263. Hätte ich das PATH-Binary als Stand genommen, wäre der Stempel um ~90 Versionen
falsch gewesen — und die Aussage „Auto Mode Default braucht v2.1.233" hätte ich für nicht erfüllt gehalten.

## Ursache
Extension, Desktop-App und CLI bringen eigene Bundles mit; ein alt installiertes CLI im PATH sagt nichts über
den laufenden Harness.

## Künftig besser (konkrete Regel)
1. Version **aus dem Bundle-Pfad** lesen (Skill-Basisverzeichnis nach dem Laden eines Bundled-Skills) und
   im Stempel als „Harness-Bundle vX" führen; Changelog-Spitze separat als „neuester Release".
2. Weicht das PATH-Binary stark ab → dem User `claude update` (bzw. Neuinstallation) empfehlen — sonst laufen
   Headless-/CI-Gates (`claude -p`) auf einer anderen Version als die interaktive Arbeit.
3. Eingebaut in `references/self-improvement.md` §Selbst-Update-Lauf Schritt 1.

Verknüpft: [[index]] · [[zeitgebundene-methodik-fakten-stempeln]]
