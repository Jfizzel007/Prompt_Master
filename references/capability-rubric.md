# Capability-Rubrik — Welches Modell für welchen Task?

Entscheidungshilfe für das Routing in Phase 2. **Default: Sonnet versuchen, bei Bedarf auf Opus eskalieren.**

## Schnell-Tabelle
| Task-Charakter | Beispiel | Modell |
|---|---|---|
| Trivial, repetitiv, hochvolumig | Dateien umbenennen, simple Formatierung, viele Mini-Lookups | **Haiku** (`claude-haiku-4-5`) |
| Klar spezifiziert, mechanisch, niedriges Risiko | Boilerplate, CRUD, Komponente nach klarer Vorgabe, Tests nach Spec, Doku | **Sonnet** (`claude-sonnet-4-6`) |
| Mehrdeutig / architektonisch / kreativ / risikoreich | API-Design, Datenmodell, Spiel-Core-Loop, Refactor mit Seiteneffekten, Security | **Opus** (`claude-opus-4-8`) |
| Verifikation / Review / Orchestrierung | Plan zerlegen, Ergebnisse prüfen, adversarialer Review | **Opus** (Orchestrator) |
| Eskalation nach Gate-Fail | Sonnet-Ergebnis hat Test/Lint/Review nicht bestanden | **Opus** |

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

## Effort-Stufen (Denkleistung pro Task/Agent)
- Verfügbar: `low · medium · high · xhigh · max`. Pro Subagent via **`effort:`-Frontmatter** setzbar (überschreibt Session-Effort).
- **Default `high`.** Höchster Bedarf an Denkleistung/Intelligenz — v. a. **Review/Verifikation** und knifflige Architektur → **`max`**.
- **`xhigh` meiden** — aktuell sehr hoher Verbrauch/Auslastung; nur sehr bewusst einsetzen.
- Effort ist **orthogonal** zum Modell: z. B. Reviewer = `model: opus` + `effort: max`; Builder = `model: sonnet` + `effort: high`.
- **Punktueller Boost:** Wort **`ultrathink`** im Prompt → maximales Nachdenken nur für diesen einen
  Schritt (statt Session-Effort hochzudrehen).

## Modell-Hebel (vor Prompt-Tuning prüfen — V4)
Wenn Output-Qualität trotz Iteration schlecht bleibt: **erst stärkeres Modell mit simplem Prompt
testen**, dann weiter am Prompt feilen. (Talk-Beleg: Sonnet-Slides + viele Regeln < Opus + 2 Zeilen —
das stärkere Modell „weiß", was gut aussieht.) Umgekehrt nach etabliertem Muster: De-Eskalation.

## Eingebautes Zwei-Modell-Routing: `opusplan`
`/model opusplan` = **Opus im Plan-Mode, Sonnet in der Ausführung** — die Session wechselt selbst.
Gute Budget-Option für lange Bau-Strecken; unser Agent-Routing (Opus orchestriert, Sonnet baut)
bleibt davon unberührt und ist die feinere Kontrolle.
