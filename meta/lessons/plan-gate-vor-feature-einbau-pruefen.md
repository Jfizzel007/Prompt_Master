---
area: scaffold
tags: [plan-gate, abo, pro, max, team, enterprise, artifacts, claude-tag, windows, feature-einbau]
---

# Meta-Lesson: Vor dem Einbau eines Harness-Features das Plan-/Plattform-Gate prüfen

- **Datum:** 2026-09-07
- **Lauf:** Selbst-Update
- **Signalquelle:** Judge

## Was passierte
Ich wollte den **Artifact-Kommentar-Loop** ins Intake einbauen (User kommentiert Spec/Mockup im Artifact,
Claude antwortet) — Vorbild Claude-Code-Team-Talk. Der Judge fand: Kommentar-Threads gibt es **nur auf Team/
Enterprise und nur bei org-intern geteilten Artifacts**; auf Pro/Max sind öffentliche Links die einzige
Teil-Option und dort sind Kommentare aus. Ebenso **Claude Tag** (Slack-Teammate): nur Team/Enterprise —
„Claude Code in Slack" dagegen auch Pro/Max. Und Split-Pane-Teammates laufen nicht im Windows Terminal.
Das Feature wäre als **kaputte Anleitung** in jedes erzeugte Projekt gewandert.

## Ursache
Anthropic-Demos und Team-Talks zeigen den Enterprise-Ausbau; Doku-Seiten nennen das Plan-Gate oft erst im
Kleingedruckten. Der User hier fährt ein **Einzel-Abo auf Windows**.

## Künftig besser (konkrete Regel)
1. Vor jedem Feature-Einbau in `references/`/`templates/` drei Fragen: **Abo oder API? Pro/Max oder Team/
   Enterprise? Windows/macOS/Linux?** — Antwort mit Doku-Zitat neben das Feature schreiben.
2. Features mit Plan-Gate als **Ausblick** kennzeichnen (wie Claude Tag), nicht als Scaffold-Baustein.
3. Fable-Regel als Muster: die *Empfehlung* (nicht verdrahten) kann richtig bleiben, auch wenn der *Grund*
   sich ändert (befristet → Budget) — den Grund immer mitschreiben, damit die Regel prüfbar bleibt.
4. Eingebaut in `references/self-improvement.md` §Selbst-Update-Lauf Schritt 5.

Verknüpft: [[index]] · [[zeitgebundene-methodik-fakten-stempeln]] · [[lokal-only-kein-git-modus]]
