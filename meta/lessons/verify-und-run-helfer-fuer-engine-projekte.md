---
area: scaffold
tags: [gates, verify, engine, godot, desktop, binary-path, permissions]
---

# Meta-Lesson: Bei sichtbaren/Engine-Projekten zwei Helfer scaffolden — headless `verify` UND GUI `run`

- **Datum:** 2026-06-18
- **Lauf:** IDLE Game (Godot-Idle-RPG, Desktop)
- **Signalquelle:** Selbst-Retro (Vor-Start-Review)

## Was passierte
Der erste Scaffold lieferte nur `tools/verify.ps1` (headless Test-Harness). Mehrere PLAN-Gates
verlangen aber **sichtbares** Verhalten („Fenster startet", „Auto-Kampf läuft sichtbar"). Dafür hätte
der Agent jedes Mal den Godot-Pfad von Hand bauen müssen → Permission-Prompt + fehleranfällig. Erst im
Nachgang kam `tools/run.ps1` (Editor/Szene starten) dazu und wurde allowlisted. Zudem lag die
Godot-`.exe` **nicht im PATH** (in `~/Downloads/`), was beide Helfer per Auto-Suche lösen mussten.

## Ursache
`references/phase-1-scaffold.md` §5 / `phase-2-orchestration.md` definieren das **Gate** primär als
headless-Check (Tests/Build). Für Projekte mit **sichtbarem Output** (Spiele, UI, Desktop-Apps) fehlt
die Vorgabe, **zusätzlich** einen einfachen, **allowlistbaren GUI-Start** zu scaffolden. Außerdem fehlt
der generelle Hinweis: **Engine-/Tool-Binary nicht als PATH-verfügbar annehmen** → Wrapper mit
Auto-Detection (Downloads/Program Files), Konsolen-Variante für stdout bevorzugen.

## Künftig besser (konkrete Regel)
1. **Sichtbare-Output-Projekte:** immer **zwei** Helfer + beide in `settings.json`-Allowlist:
   - `verify` (headless, deterministisch) — das eigentliche Gate.
   - `run` (GUI/Editor/Szene) — für „mit eigenen Augen prüfen"-Gates (vgl. Built-in `/run`).
2. **Binary-Auflösung robust:** Wrapper detektiert die Engine-`.exe` (env-Override → Downloads →
   Program Files), kein PATH-Zwang; Konsolen-Variante bevorzugen (stdout/Fehler sichtbar).
3. **Promotion-Kandidat:** als Satz in `references/phase-1-scaffold.md` §5 („bei sichtbarem Output:
   verify + run scaffolden, beide allowlisten") + Erwähnung in `power-features.md` (Permissions).

Verknüpft: [[index]] · [[mcp-abhaengigkeit-pro-projekt-verdrahten]]
