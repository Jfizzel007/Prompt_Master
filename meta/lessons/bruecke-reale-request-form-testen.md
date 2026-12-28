---
area: scaffold
tags: [lokales-modell, bruecke, proxy, chat-template, verify]
---

# Meta-Lesson: Brücke zu Fremd-Modellen gegen die REALE Harness-Request-Form testen

- **Datum:** 2026-07-10
- **Lauf:** Fremdmodell-Prüfstand (Agents-A1 fährt das Claude-Code-Harness via LM Studio)
- **Signalquelle:** User-Feedback (Live-Fehlerlog 2026-07-08) + Selbst-Retro

## Was passierte
Mein Brücken-Design (LiteLLM als Format-Übersetzer Anthropic→OpenAI) ging am echten Problem
vorbei. Live-Befund: **LM Studio spricht `/v1/messages` inzwischen nativ** (verifiziert
2026-07-08) — gescheitert ist es an etwas anderem: Claude Code schickt **System-Messages
mitten im messages-Verlauf**, und das Qwen3.5-Chat-Template von Agents-A1 wirft dann hart
„System message must be at the beginning". LiteLLM hätte das **nicht** behoben. Lösung war
ein eigener ~130-Zeilen-Stdlib-Sanitizer (`mini_proxy.py`: mittige system→user) + Stufe-4-
Verify, das exakt diese Request-Form als Regressionstest nachstellt.

## Ursache
Ich habe die Brücke gegen eine **idealisierte** Anfrage entworfen (ein user-Turn), nicht gegen
das, was das Harness **wirklich** sendet (System-Blöcke mitten im Verlauf, `cache_control`,
Tool-Schemata, Modell-IDs wie `claude-opus-4-8`). Chat-Templates lokaler Modelle sind strenger
als APIs — der Engpass sitzt im Template, nicht im Wire-Format. Zudem war mein Tool-Wissen
(„LiteLLM nötig") stale — bestätigt [[zeitgebundene-methodik-fakten-stempeln]].

## Künftig besser (konkrete Regel)
Scaffold-Modus „fremder Fahrer im Claude-Harness": (1) Verify-Skript muss die **reale**
Request-Form testen (mind.: System-Message mitten im Verlauf + Tool-Call-Roundtrip), nicht nur
Hello-World. (2) Brücke als **dünnsten möglichen Sanitizer** bauen (Stdlib, im Projekt,
gemockt testbar), nicht als dicken Übersetzer — erst Live-Fehler zeigen, was zu sanitizen ist.
(3) Fähigkeiten des Runtimes (LM Studio & Co.) am Lauf-Tag verifizieren, mit Datum stempeln.
→ Einbau-Kandidat: `references/phase-1-scaffold.md` neuer Unterabschnitt „Modus C".

Verknüpft: [[index]] · [[leitplanken-aus-code-fuer-schwache-fahrer]] · [[zeitgebundene-methodik-fakten-stempeln]]
