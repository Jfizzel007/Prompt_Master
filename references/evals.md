# Evals, Gates & QA-Loops — die Verbesserungs-Maschine

> Quelle: Talks V2/V3/V4/V6. **Gates sind Mini-Evals.** Wer misst, verbessert gezielt
> („Hill Climbing"); wer nicht misst, fliegt blind. Dieses Dokument macht die PLAN-Gates
> zu einem echten Eval-System — inkl. der wörtlichen Prompt-Patterns aus den Anthropic-Talks.

## 1) Grader-Wahl (immer von oben)
| Was gemessen wird | Grader | Beispiele |
|---|---|---|
| Zählbar/strikt | **Code-Grader** (deterministisch) | Tests grün, Build ok, Lint, Count/Regex, Datei existiert |
| Effizienz | **Code-Grader** | Turn-Count, Tokens, Laufzeit („Diamanten-pro-Token": Ergebnis ÷ Aufwand) |
| Qualität/Nuance/„taste" | **LLM-Judge** (Rubric 0–5) | Lesbarkeit, Layout, Ton, Spielgefühl |
| „Welches von beiden ist besser?" | **Pairwise** | 2 Design-Richtungen, 2 Textfassungen |
| Mehr Determinismus nötig | **Multi-Judge** (best-of-3, Mehrheit) | wichtige Abnahmen |
| Goldstandard, selten | **Human** | finale Abnahme, Stichproben |

Regel: **erst deterministisch abdecken, was deterministisch geht** — Judges nur für den Rest.

## 2) LLM-Judge richtig bauen (die 4 Tricks aus V4)
1. **Reihenfolge (autoregressiv!):** Der Judge MUSS **erst Gründe sammeln, dann scoren** —
   gibt er zuerst die Zahl aus, rationalisiert er sie nur noch. Prompt-Muster:
   > *„Sammle zuerst Gründe: warum könnte es gut sein, warum schlecht (Pros & Contras, mit
   > Datei-/Stellenbezug). Erst DANACH, auf Basis aller Gründe zusammen, dein finales Urteil."*
2. **Rubric pro Kriterium beschreiben**, nicht nur benennen: je Dimension 1–2 Sätze, worauf zu
   achten ist (V4-Beispiel: „Titel einfach & klar; Fließtext knapp; konsistente, lesbare
   Fontgröße/-farbe …"). Dimensionen getrennt scoren (z. B. Text · Layout · Farbe · Kohärenz, 0–5).
3. **Anker-Beispiele kalibrieren:** beschreiben, was eine **0** ist („alles furchtbar — typische
   Anzeichen: …") und was eine 5. Sonst driften Scores nach oben.
4. **Judge selbst überwachen:** Warnsignale aus dem Talk — Judge gab 4–5 für offensichtlich
   schlechte Slides und eine **5 für ein Bild, das gar nicht existierte**. → Stichproben-Human-Review
   der Judge-Urteile; misst der Grader das Falsche → nachschärfen. **„Saturation"** = Eval liefert
   keine actionable Info mehr → Eval erweitern statt weiter messen.
- Bei halluzinationsanfälligen Domänen (Recht, Medizin, Zahlen): zusätzlicher **Refute-Agent**,
  der Aussagen gezielt zu widerlegen versucht.

## 3) Der QA-Loop (wörtlich übernehmen — wirkt überall)
Creator-Agent ↔ Kritiker-Agent, vor jedem Abhaken:
> **„Required QA loop. Assume there are problems — your job is to find them. Approach QA as a
> bug hunt, not a confirmation step."**
> *(dt.: „Pflicht-QA: Nimm an, es GIBT Probleme — deine Aufgabe ist, sie zu finden. QA ist eine
> Bug-Jagd, kein Bestätigungsschritt.")*

Ergänzung für Claude 5 (verifiziert 2026-09-08): den Kritiker **nicht** vorfiltern lassen („nur
Wichtiges melden") — Sonnet 5/Opus 5 befolgen das wörtlich und lassen echte Bugs unter der Schwelle
still weg. Stattdessen **alles melden mit Schwere + Konfidenz**, Filtern im nächsten Schritt
(`references/prompting-claude-5.md` §4).

Und für visuelle/ausführbare Artefakte der zweite Teil (V4):
> *„Rendere das Ergebnis (Bild/Screenshot/Lauf), inspiziere jedes Stück selbst, fixe die Probleme,
> rendere neu, inspiziere neu — hör nicht auf, bevor mindestens EIN kompletter
> Fix-und-Verify-Zyklus abgeschlossen ist."*

## 4) Hill-Climbing-Workflow (V2 — der Anthropic-Kernprozess)
1. **Baseline messen** (alle Gates/Evals einmal laufen lassen, Stand notieren).
2. **Triage mit Claude** — Fehler nicht selbst durchwühlen. Wörtliches Muster aus dem Talk:
   > *„Schau dir [Eval-Ergebnisse/Logs] und [zentrale Datei] an. Welche gemeinsamen Themen/
   > Root-Causes siehst du in den Fehlschlägen? Hast du Vorschläge — z. B. Skills statt langem
   > System-Prompt (Progressive Disclosure)?"*
   Typische Root-Cause-Klassen (aus V2): **(a)** Modell übernimmt Arbeit, für die ihm ein Tool
   fehlt · **(b)** Output-Struktur nicht durchgesetzt (bes. Subagent→Orchestrator) ·
   **(c)** Widersprüche im zu langen Kontext (Kontext-Problem, KEIN Modellproblem).
3. **EINE Variable ändern** (Tool/Skill/Prompt/Modell) → 4. **neu messen** → iterieren.
- Eval-Naming-Konvention aus V2 (optional): **R**n = Regression (single-turn), **F**n = Failure-Mode
  (multi-turn) — macht Regressionsschutz vs. Fehlerjagd sichtbar.
- **Modell-Hebel zuerst prüfen:** „stärkeres Modell + simpler Prompt" schlägt oft stundenlanges
  Prompt-Tuning (V4: Sonnet→Opus löste Emoji-/Font-Probleme ohne jede Regel).

## 5) Probes, Fixtures, Invarianten (agent-native Verifikation, V6)
Für jedes prüfbare Artefakt (Komponente, Modul, Spielsystem):
- **Schema** (was es können muss) · **Fixtures** (bekannte Zustände zum Laden) ·
  **Invarianten** (müssen IMMER gelten) · **Probes** (drücken **bewusst vom Happy Path weg**).
- UI: Zustand **maschinenlesbar in den DOM** publizieren (`data-verify`-Attribute mit z. B.
  `total/done/active`) statt DOM zu scrapen → Verifikation läuft unabhängig vom App-State;
  Playwright MCP kann klicken & screenshotten.
- **3 Oberflächen, gleiche Logik:** human (Dashboard/Anschauen) · agent-first (Claude führt
  `verify` aus / klickt per Playwright) · headless (CI, `claude -p` — siehe power-features §7).
- **Beweis festhalten:** Screenshots/Clips der Verifikation in `verify/artifacts/` ablegen —
  das Cloud-Code-Team zeichnet so faktisch alle Frontend-Änderungen auf („Beweisbündel").

## 6) Minimal-Eval-Harness fürs erzeugte Projekt (nur bei Bedarf ausbauen)
Stufe 1 (immer): PLAN-Gates = pro Schritt ein prüfbares Kriterium + `{{VERIFY_BEFEHL}}`.
Stufe 2 (wenn Qualität „taste"-lastig wird): `evals/`-Ordner —
```
evals/
  tasks.md        # Tabelle: ID (R1, F1, …) · Eingabe · Erwartung · Grader-Typ
  rubric.md       # Judge-Dimensionen + Beschreibungen + Anker (0 & 5)
  results.md      # Verlauf: Datum · Stand · was geändert (Hill-Climbing-Log)
```
Judge-Läufe macht der Reviewer-Agent (Gründe→Score!), deterministische Checks der Verify-Befehl.
**Evals wachsen mit:** neue Anforderung → neuer Task/Grader, NICHT neue Regel in die CLAUDE.md.

Stufe 3 (**Ausnahme** — große Audits/Migrationen, nie Standard-Gate): **Workflow-Verify.** Das Muster des
Claude-Code-Teams: Fan-out über Befunde → **je Befund eine adversariale Prüfung aus mehreren Perspektiven**
→ Filter → nur bestätigte Befunde ans Verdict. Der Orchestrierungs-Code ist deterministisch (eine for-Schleife
vergisst keinen Befund), die Prüfung ist agentisch. Mitgeliefertes Beispiel: `/deep-research`. Eigener Aufruf:
*„use a workflow: audit X, adversarially verify each finding before reporting it"* — Opt-in, zählt voll gegen
das Plan-Limit, Richtwert <15 Agenten; bewährte Runs per `s` im `/workflows`-View als Command speichern
(`references/power-features.md` §9b).
