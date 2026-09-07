# Capability-Rubrik — Welches Modell für welchen Task?

Entscheidungshilfe für das Routing in Phase 2. **Default: Sonnet versuchen, bei Bedarf auf Opus eskalieren.**
*(Modell-Stand **verifiziert 2026-09-07** — Quellen: gebündelter `claude-api`-Skill + code.claude.com/docs/
model-config + support.claude.com „Fable models on your plan". Claude-5-Familie komplett: **Fable 5.1** (Spitze)
· **Opus 5** · **Sonnet 5** · Haiku 4.5. Opus 4.8 bleibt verfügbar, ist aber nirgends mehr Default.)*

## Regel Nr. 1: Aliasse statt IDs (driftsicher)
In **Agent-Frontmatter, Commands und Templates nur Aliasse** schreiben: `model: opus` · `sonnet` · `haiku`.
Aliasse lösen auf das jeweils aktuelle Modell auf (`opus` → Opus 5, `sonnet` → Sonnet 5, `haiku` → Haiku 4.5,
`fable`/`best` → Fable 5.1). Zwei Modellwechsel in Folge (Opus 4.8→5, Fable 5→5.1) haben gezeigt: volle IDs in
Templates veralten in Wochen. Volle IDs nur in Prosa **mit Datumsstempel**. `fable`/`best` nie in Projekt-
Frontmatter verdrahten (Budget, s. u.).

## Schnell-Tabelle
| Task-Charakter | Beispiel | Modell |
|---|---|---|
| Trivial, repetitiv, hochvolumig | Dateien umbenennen, simple Formatierung, viele Mini-Lookups | **Haiku** (`haiku` → `claude-haiku-4-5`) |
| Klar spezifiziert, mechanisch, niedriges Risiko — **und normales Coding** | Boilerplate, CRUD, Komponente nach klarer Vorgabe, Tests nach Spec, Doku, Standard-Features | **Sonnet** (`sonnet` → `claude-sonnet-5` — nahezu Opus-Coding-Qualität zu 2/5 des Preises, 1M Kontext) |
| Mehrdeutig / architektonisch / kreativ / risikoreich | API-Design, Datenmodell, Spiel-Core-Loop, Refactor mit Seiteneffekten, Security | **Opus** (`opus` → `claude-opus-5`) |
| Verifikation / Review / Orchestrierung | Plan zerlegen, Ergebnisse prüfen, adversarialer Review | **Opus** (Orchestrator) |
| Eskalation nach Gate-Fail | Sonnet-Ergebnis hat Test/Lint/Review nicht bestanden | **Opus** |
| Härteste Long-Horizon-Arbeit (bewusste Ausnahme) | Übernacht-Läufe, komplexeste Migrationen/Analysen, Meta-/Setup-Arbeit (Prompt Master selbst) | **Fable 5.1** (`fable` → `claude-fable-5-1`) — ⚠️ Budget-Hinweis unten |

**Preise (Claude API, pro 1M Tokens In/Out, verifiziert 2026-09-07):** Haiku 4.5 $1/$5 · Sonnet 5 **$2/$10**
· Opus 5 **$5/$25** · Fable 5.1 **$10/$50** (Cache-Reads $0.25). Fast Mode (`/fast`): Opus 5 (und 4.8),
~$10/$50, Research Preview **nur Claude API**.

**Defaults je Plan in Claude Code:** Max / Team-Premium / Enterprise / API → **Opus 5**; Pro / Team-Standard →
**Sonnet 5**. **Fable ist auf keinem Plan Default** — nur explizit per `/model fable` (bzw. `best`).

> **⚠️ Fable 5.1 & Abo (Stand 2026-09-07 — ersetzt die alte „befristet bis ~2026-07-07"-Aussage, die falsch war):**
> Fable 5.1 ist auf allen bezahlten Plänen **dauerhaft** verfügbar. **Max:** im Plan enthalten bis **50 % des
> wöchentlichen Usage-Limits**, darüber Usage-Credits. **Pro:** *nicht* im Limit enthalten → von Anfang an nur
> gegen Usage-Credits. Konsequenz für Scaffolds bleibt: Fable **nicht in Projekt-Routing/Agent-Frontmatter
> verdrahten** — nicht weil es wegfällt, sondern weil es das halbe Wochenbudget frisst (Max) bzw. Extra-Geld
> kostet (Pro). Fable ad hoc für Meta-/Setup-Arbeit und die härtesten Einzelaufgaben; Projekte laufen dauerhaft
> auf **Opus 5 + Sonnet 5 + Haiku**.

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
- **Erst Effort senken, dann Modell wechseln:** Das stärkste Modell bei `medium` schlägt oft das schwächere bei
  `xhigh` — und behält denselben Prompt-Cache. Kosten pro **erledigtem Task** zählen, nicht pro Request.

## Effort-Stufen (Denkleistung pro Task/Agent) — verifiziert 2026-09-07
- Verfügbar: `low · medium · high · xhigh · max` auf Fable 5.1/5, Opus 5/4.8/4.7 und Sonnet 5 (Opus/Sonnet 4.6:
  ohne `xhigh`). Pro Subagent via **`effort:`-Frontmatter** setzbar (überschreibt Session-Effort).
- **Claude-Code-Default ist `high`** (nicht `xhigh` — einzige Ausnahme: Opus 4.7). Höchster Bedarf an
  Denkleistung — v. a. **Review/Verifikation** und knifflige Architektur → **`max`** (neigt zum Overthinking,
  also nur wo Korrektheit > Kosten). **Coding-/Agentic-Builder auf Opus 5/Sonnet 5 dürfen `xhigh`** (tieferes
  Reasoning bei höherem Token-Verbrauch — die frühere Regel „xhigh meiden" ist überholt).
- **Fable 5.1:** bei `high` starten und nur bei Bedarf hochgehen — höhere Intelligenz-Decke, mehr Effort ist
  dort nicht automatisch besser. Prompts für Fable eher **weniger** vorschreibend als für Opus.
- **`ultracode` ist KEIN Effort-Level**, sondern ein Claude-Code-Setting: sendet `xhigh` **und** lässt Claude für
  substanzielle Aufgaben **Dynamic Workflows** (viele Subagenten, skriptgesteuert) orchestrieren. Aktivieren:
  `/effort ultracode` · `claude --effort ultracode` · `"ultracode": true` in settings. Explizites Opt-in wegen
  Token-Kosten — Details `references/power-features.md` §9b.
- Effort ist **orthogonal** zum Modell: z. B. Reviewer = `model: opus` + `effort: max`; Builder = `model: sonnet`
  + `effort: high` (Coding-lastig: `xhigh`).
- **Punktueller Boost:** Wort **`ultrathink`** im Prompt → maximales Nachdenken nur für diesen einen Schritt.

## Modell-Hebel (vor Prompt-Tuning prüfen — V4)
Wenn Output-Qualität trotz Iteration schlecht bleibt: **erst stärkeres Modell mit simplem Prompt
testen**, dann weiter am Prompt feilen. (Talk-Beleg: Sonnet-Slides + viele Regeln < Opus + 2 Zeilen —
das stärkere Modell „weiß", was gut aussieht.) Umgekehrt nach etabliertem Muster: De-Eskalation.

## Eingebautes Zwei-Modell-Routing: `opusplan`
`/model opusplan` = **Opus im Plan-Mode, Sonnet in der Ausführung** — die Session wechselt selbst
(weiterhin aktiv, verifiziert 2026-09-07; `opus[1m]`/`sonnet[1m]` erzwingen 1M-Kontext — Opus 5 und Sonnet 5
haben 1M ohnehin). Gute Budget-Option für lange Bau-Strecken; unser Agent-Routing (Opus orchestriert,
Sonnet baut) bleibt davon unberührt und ist die feinere Kontrolle. Seit Sonnet 5 ist der Spargewinn kleiner —
Sonnet 5 allein trägt normales Coding oft schon.
