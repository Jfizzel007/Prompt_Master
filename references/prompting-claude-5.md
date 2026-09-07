# Prompting für die Claude-5-Familie — was in Templates, Agents und Commands stehen soll (verifiziert 2026-09-08)

> Quelle: gebündelter `claude-api`-Skill (`shared/model-migration.md` §„Behavioral shifts" für Fable 5.1,
> Opus 5, Sonnet 5; `shared/prompt-audit.md`). Gilt für **alles, was der Prompt Master erzeugt** (Projekt-
> CLAUDE.md, `agents/*.md`, `commands/*.md`) und für seine eigenen Prompts. Zeitgebunden — beim
> Selbst-Update-Lauf (`self-improvement.md`) mit re-recherchieren.

## 1) Grundton: Ziel + Grenzen + Grund, nicht Choreografie
Prompts und Skills, die für ältere Modelle geschrieben wurden, sind für Fable 5.1/Opus 5 **zu
vorschreibend und senken die Qualität** (Doku wörtlich: „de-prescribe migrated prompts and skills").
- **Schritt-für-Schritt nur, wo die Reihenfolge wirklich zählt** (Gate-Loop, Migration, Geld-Buchung).
  Für Urteils-Aufgaben: Outcome, Constraints, Verifikation nennen — den Plan macht das Modell.
- **Druck-Sprache raus:** „CRITICAL/WICHTIG/PFLICHT/NIEMALS" in normaler Lautstärke sagen, **mit Grund**.
  Mehrere Verbote hintereinander ankern das Modell eher auf den Fehler. Regel = Verhalten + Warum.
- **Beschreibe Erfolg statt Misserfolg:** „Melde X mit Y" schlägt „Vergiss nicht, nie ohne Y zu melden".
- **Kein Padding:** generische Tugenden („sei gründlich, sei genau"), Wiederholung als Verstärkung,
  „Think step by step"/Scratchpad-Anweisungen (Adaptive Thinking + `effort` ersetzen das) — löschen.
- **Grund mitgeben** (Fable arbeitet messbar besser, wenn es den Zweck kennt):
  > *„Ich arbeite an [größere Aufgabe] für [wen]. Sie brauchen [was das Ergebnis ermöglicht].
  > Mit dem im Kopf: [Auftrag]."*
- **Sonnet 5 nimmt Anweisungen wörtlich:** Geltungsbereich explizit („für jeden Abschnitt, nicht nur
  den ersten"); Stil-Reste aus alten Prompts („sei knapp") neu prüfen — sie über-wirken jetzt.

## 2) Scope halten — der eine Absatz, der Ausweitung fast auf null bringt
In jeden **Builder** (und sinngemäß in die Projekt-CLAUDE.md):
> Liefere, was beauftragt ist, im gemeinten Umfang. Mehrdeutiges wie ein sorgfältiger Kollege lesen:
> Routine-Entscheidungen selbst treffen, nachfragen nur, wenn verschiedene Lesarten zu wesentlich
> anderer Arbeit führen. Findest du nebenbei einen Bug, ein Performance-Problem oder Verhalten, das der
> Auftrag nicht nennt: **nicht** fixen/optimieren/erweitern, sondern als Follow-up im Bericht nennen.
> Keine Features, Refactorings, Abstraktionen, Fallbacks oder Validierungen über den Auftrag hinaus;
> Validierung nur an Systemgrenzen. Tests nur, wo der Auftrag sie verlangt oder das Repo sie für diese
> Art Änderung führt — Scratch-Checks nicht als Dauer-Tests committen. Die **ganze** Aufgabe liefern;
> „fertig" erst, wenn alles verifiziert ist; was nicht geht, benennen statt still verkleinern.
Dazu für Fable (neigt zu Ganzdatei-Rewrites): *„Editiere chirurgisch statt die Datei neu zu schreiben,
wenn es das Ergebnis nicht ändert."* (= Karpathy „Surgical Changes", jetzt mit Begründung.)

## 3) Fortschritt belegen — gegen erfundene Statusmeldungen
Ein Satz, der in Anthropics Tests fabrizierte Berichte „nearly eliminated":
> Prüfe jede Fortschritts-Behauptung gegen ein Tool-Ergebnis **dieser Session**, bevor du sie
> berichtest. Berichte nur, wofür du auf Evidenz zeigen kannst; Unverifiziertes ausdrücklich als solches.
> Schlagen Tests fehl: sag es mit dem Output. Wurde ein Schritt übersprungen: sag das.
Unser **Rückgabe-Vertrag** (Geändert · Verifiziert wörtlich · Annahmen · Offenes) ist die Form dazu.

## 4) Review-Agenten: Coverage zuerst, Filtern danach
Sonnet 5 und Opus 5 befolgen „nur Korrektheits-Befunde, keine Nits" **wörtlich** — sie finden die Bugs,
melden aber alles unter der Schwelle nicht → **Recall sinkt**, obwohl die Fähigkeit stieg. Darum:
> Melde **jeden** Befund, auch unsichere und geringfügige. Nicht nach Wichtigkeit oder Konfidenz
> filtern — das macht ein nachgelagerter Schritt. Je Befund: **Schwere** (`GATE` = verletzt Gate/
> Anforderung/Korrektheit · `RISIKO` = fragil/unklar · `STIL` = Lesbarkeit/nice-to-have) und
> **Konfidenz** (hoch/mittel/niedrig) angeben.
Das **Verdict** (PASS/FAIL) zählt dann **nur `GATE`**; `RISIKO`/`STIL` stehen als Information darüber und
lösen kein FAIL aus. So bleibt „kein Over-Engineering" (der Orchestrator handelt nicht auf Nits), ohne
dass der Reviewer stumm filtert. Reihenfolge bleibt: erst Befunde, dann Urteil.

## 5) Delegation & Verifikation — Opus 5 macht beides von selbst zu viel
- **Opus 5 delegiert zu bereitwillig** (Umkehr zu Opus 4.8). Jeder Subagent baut Kontext neu auf und
  liefert einen Bericht, den der Orchestrator wieder liest. Regel für `/next`: **wenige Tool-Calls →
  selbst machen**; Builder nur für **größere, unabhängige** Stücke; parallel nur bei echt getrennten
  Strängen; einmal präzise briefen statt nachbriefen; delegierte Arbeit nicht neu herleiten.
- **Opus 5 verifiziert von selbst.** „Double-check"-/„verify before responding"-Anweisungen erzeugen
  Über-Verifikation — streichen. Der **Reviewer-Subagent bleibt** als *frischer Blick*, aber nur für
  **nicht-triviale/riskante** Schritte; triviale Schritte: deterministischer Verify reicht. Grund, der
  auch für einen Opus-5-Orchestrator gilt: Der Reviewer ersetzt nicht die Verifikations*fähigkeit*
  (die hat Opus 5 selbst), sondern den **Autor-Kontext-Bias** — wer die Änderung schrieb, prüft sie mit
  denselben Annahmen (Fable-Doku: separate Verifier-Subagenten schlagen Selbstkritik).
- **Fable 5.1 delegiert zuverlässig und asynchron:** Subagenten laufen lassen und weiterarbeiten,
  eingreifen, wenn einer abdriftet oder Kontext fehlt.

## 6) Kommunikation — Ergebnis zuerst, lesbar statt komprimiert
Opus 5 schreibt länger, Fable 5.1 dichter und narrationsärmer. Ein Block, der beides kalibriert:
> Vor dem ersten Tool-Call in einem Satz sagen, was du vorhast; unterwegs kurze Updates bei
> Richtungswechseln. Am Ende **Ergebnis zuerst** („was ist passiert / was hast du gefunden"), dann die
> Details. Lesbar schlägt kurz: Kürze durch Weglassen (was die nächste Entscheidung nicht ändert), nicht
> durch Fragmente, Pfeilketten oder selbst erfundene Kürzel. Wer nur die letzte Nachricht liest, muss
> das ganze Bild haben.
- Alte „nicht narrieren / alles für den Schlussbericht aufheben"-Zeilen **entfernen** (Fable narriert
  sonst zu wenig). Anti-Formatierungs-Regeln ersetzen durch „Listen, wenn der Inhalt mehrgliedrig ist".
- Selbst-Korrekturen nur nennen, wenn sie das Ergebnis des Users ändern (Opus 5 ruminiert sonst).

## 7) Autonome Läufe (Routines, lange `/next`-Strecken)
Für Läufe ohne Zuschauer (Fable neigt spät in langen Sessions dazu, den nächsten Schritt nur
anzukündigen oder unnötig um Erlaubnis zu fragen):
> Du arbeitest autonom; der User schaut nicht zu und kann nicht antworten. Reversible Schritte, die aus
> dem Auftrag folgen: ausführen, nicht fragen. Anhalten nur bei destruktiven Aktionen oder echten
> Scope-Entscheidungen. Bevor du die Runde beendest: ist dein letzter Absatz ein Plan, eine Frage oder
> ein Versprechen („ich werde…")? Dann tu es jetzt. Runde nur beenden, wenn fertig oder blockiert.
Ausnahme mitgeben: Beschreibt der User ein Problem oder denkt laut, ist die **Einschätzung** das
Ergebnis — nicht der Fix.

## 8) Design-Richtungen mit Sonnet 5
Sonnet 5 fällt bei offenen UI-Briefings in eine Standard-Optik; „mach es cleaner" wechselt nur die
Standard-Palette. Zwei Wege, die funktionieren: (a) **konkrete Vorgabe** (Palette-Hex, Schrift, Layout,
Abstände) — Sonnet folgt exakt; (b) **erst 4 unterschiedliche Richtungen vorschlagen** (Hintergrund-Hex /
Akzent-Hex / Schrift + Einzeiler-Begründung), User wählt, dann nur diese bauen. Dazu:
> Keine generische KI-Ästhetik: keine abgenutzten Schriften (Inter, Roboto, Arial, System-Fonts),
> keine Klischee-Paletten (lila Verläufe), keine vorhersehbaren Layouts. Eigenständige Typografie,
> kohärente Farben, Mikro-Interaktionen.

## 9) Effort in einem Satz
`high` ist Default und Startpunkt. Fable 5.1 bei `low`/`medium` schlägt oft ältere Modelle bei `xhigh`
→ **erst Effort senken, dann Modell wechseln**; `xhigh`/`max` nur, wo Messung Gewinn zeigt (bei langen
Deliverables verdoppelt `max` die Tokens durch Vorab-Entwurf im Denken). `max` neigt zu Overthinking.

## 10) Fossilien-Check für eigene Templates (aus `prompt-audit.md`)
Vor jeder Übergabe einmal über die erzeugten Prompts grep'en:
- Druck-Sprache (`WICHTIG|PFLICHT|NIEMALS|CRITICAL|MUST`) → normal formulieren + Grund.
- Verbotslisten → positive Regel; Verbote nur behalten, deren Fehler auf dem Zielmodell reproduziert.
- Modell-Workarounds ohne Modellnamen („bekanntes Problem", Datums-Bedingungen) → raus oder stempeln.
- „Nach N Tool-Calls zusammenfassen", harte Wortlimits, „zeige dein Denken" → raus.
- Beispiele: mehrere, bewusst verschieden, als *illustrativ* markiert — ein einzelner Gold-Output
  friert das Verhalten ein.
- Nicht durchgesetzte Regeln (kein Hook, kein Gate, kein Review prüft sie) → in Code (Hook/Deny/
  Validator) oder streichen.
Ausnahme bleibt **Modus C (fremde/schwache Fahrer)**: dort sind harte Zahlen, Riegel und Selbst-Checks
absichtlich (`meta/lessons/leitplanken-aus-code-fuer-schwache-fahrer.md`) — das ist Leitplanke aus Code,
nicht Druck-Prosa.
