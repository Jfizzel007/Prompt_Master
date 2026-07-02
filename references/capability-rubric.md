# Capability-Rubrik — Welches Modell für welchen Task?

Entscheidungshilfe für das Routing in Phase 2. **Default: Sonnet versuchen, bei Bedarf auf Opus eskalieren.**
*(Modell-Stand verifiziert 2026-07-02 — Claude-5-Familie: Sonnet 5 erreicht bei Coding/Agentic nahezu
Opus-Qualität; Fable 5 ist die neue Spitzenklasse ÜBER Opus.)*

## Schnell-Tabelle
| Task-Charakter | Beispiel | Modell |
|---|---|---|
| Trivial, repetitiv, hochvolumig | Dateien umbenennen, simple Formatierung, viele Mini-Lookups | **Haiku** (`claude-haiku-4-5`) |
| Klar spezifiziert, mechanisch, niedriges Risiko — **und inzwischen auch normales Coding** | Boilerplate, CRUD, Komponente nach klarer Vorgabe, Tests nach Spec, Doku, Standard-Features | **Sonnet** (`claude-sonnet-5` — nahezu Opus-Coding-Qualität zu 3/5 des Preises) |
| Mehrdeutig / architektonisch / kreativ / risikoreich | API-Design, Datenmodell, Spiel-Core-Loop, Refactor mit Seiteneffekten, Security | **Opus** (`claude-opus-4-8`) |
| Verifikation / Review / Orchestrierung | Plan zerlegen, Ergebnisse prüfen, adversarialer Review | **Opus** (Orchestrator) |
| Eskalation nach Gate-Fail | Sonnet-Ergebnis hat Test/Lint/Review nicht bestanden | **Opus** |
| Härteste Long-Horizon-Arbeit (bewusste Ausnahme) | Übernacht-Läufe, komplexeste Migrationen/Analysen, wo Opus scheitert | **Fable 5** (`claude-fable-5`) — ⚠️ siehe Hinweis unten |

**Preise (pro 1M Tokens, In/Out, Stand 2026-07):** Haiku $1/$5 · Sonnet 5 $3/$15 (Intro $2/$10 bis
2026-08-31) · Opus 4.8 $5/$25 · Fable 5 $10/$50.

> **⚠️ Fable 5 & unser Abo-Modell:** Wir arbeiten im Claude-Abo (nicht API-Abrechnung). Fable 5 ist
> dort nur **befristet** enthalten (ab ~2026-07-07 nur noch gegen API-Kosten). Darum: Fable 5 **nicht
> in Projekt-Routing/Agent-Frontmatter verdrahten** — Projekte müssen dauerhaft mit
> **Opus 4.8 + Sonnet 5 + Haiku** laufen. Fable 5 nur ad hoc nutzen, solange verfügbar (z. B. für
> Meta-/Setup-Arbeit wie den Prompt Master selbst).

## Eskalations-Trigger (von Sonnet → Opus)
Eskaliere, wenn **einer** zutrifft:
- Verifikations-Gate gescheitert (Build/Test/Lint/Typecheck/Review/Laufzeit).
- Subagent dreht sich im Kreis / unsicher / widersprüchliche Annahmen.
- Task berührt Architektur, Sicherheit, Datenintegrität oder schwer reversible Änderungen.
- Viel verstreuter Kontext nötig (großer Diff, viele Dateien gleichzeitig).

## De-Eskalation (Opus → Sonnet/Haiku)
- Sobald ein Muster etabliert ist (z. B. "weitere 10 Komponenten nach demselben Schema"),
  die Wiederholung an Sonnet/Haiku geben. (Vgl. Video 2: wiederverwendbares Muster definieren, dann skalieren.)

## Token-/Kosten-Disziplin
- Erst billig (Sonnet/Haiku) versuchen; Opus gezielt für Denken/Kontrolle/Eskalation.
- Mehr Turns mit billigem Modell sind ok, solange das Gate hält und Tokens/Kosten gesamt sinken.
- Bei Tie/Unsicherheit: lieber Sonnet + ein Opus-Review als alles auf Opus.

## Effort-Stufen (Denkleistung pro Task/Agent) — aktualisiert 2026-07-02
- Verfügbar: `low · medium · high · xhigh · max`. Pro Subagent via **`effort:`-Frontmatter** setzbar (überschreibt Session-Effort).
  `xhigh`/`max` nur auf Opus 4.8/4.7, Fable 5 und Sonnet 5 (`max` auch Sonnet 4.6).
- **Default `high`.** Höchster Bedarf an Denkleistung — v. a. **Review/Verifikation** und knifflige Architektur → **`max`**.
- **`xhigh` ist rehabilitiert:** offiziell empfohlen für Coding/Agentic auf Opus 4.8 und Sonnet 5
  (Claude Code hebt den Default auf Pro/Max-Plänen selbst auf `xhigh`). Die frühere Regel „xhigh
  meiden" gilt nicht mehr. **Fable 5:** bei `high` starten und nur bei Bedarf hochgehen — höhere
  Intelligenz-Decke, mehr Effort ist dort nicht automatisch besser.
- Effort ist **orthogonal** zum Modell: z. B. Reviewer = `model: opus` + `effort: max`; Builder = `model: sonnet` + `effort: high` (Coding-lastig: `xhigh`).
- **Punktueller Boost:** Wort **`ultrathink`** im Prompt → maximales Nachdenken nur für diesen einen
  Schritt (statt Session-Effort hochzudrehen).

## Modell-Hebel (vor Prompt-Tuning prüfen — V4)
Wenn Output-Qualität trotz Iteration schlecht bleibt: **erst stärkeres Modell mit simplem Prompt
testen**, dann weiter am Prompt feilen. (Talk-Beleg: Sonnet-Slides + viele Regeln < Opus + 2 Zeilen —
das stärkere Modell „weiß", was gut aussieht.) Umgekehrt nach etabliertem Muster: De-Eskalation.

## Eingebautes Zwei-Modell-Routing: `opusplan`
`/model opusplan` = **Opus im Plan-Mode, Sonnet in der Ausführung** — die Session wechselt selbst
(weiterhin aktiv & stabil, verifiziert 2026-07; auch als `opusplan[1m]` mit 1M-Kontext).
Gute Budget-Option für lange Bau-Strecken; unser Agent-Routing (Opus orchestriert, Sonnet baut)
bleibt davon unberührt und ist die feinere Kontrolle. Seit Sonnet 5 ist der Spargewinn kleiner —
Sonnet 5 allein trägt normales Coding oft schon.
