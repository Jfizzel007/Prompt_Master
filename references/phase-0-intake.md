# Phase 0 — Intake / Interview (gesprächig)

**Ziel:** Aus einer groben Idee eine vollständige, verifizierbare **Spec** machen — durch ein
**echtes Gespräch**, nicht durch Multiple-Choice. (Bitter Lesson: das Modell holt Requirements besser
aus dem User, als der User sie vorab formuliert.)

## Stil — so wird interviewt
1. **Erst frei beschreiben lassen.** Eröffne mit einer offenen Bitte:
   *"Beschreib dein Projekt in deinen eigenen Worten — was soll es sein, für wen, und welches
   Gefühl/Ziel hat es?"* Lass den User ausreden.
2. **Zurückspiegeln.** Fasse in 1–2 Sätzen zusammen, was du verstanden hast ("Hab ich das richtig: …?").
3. **Gezielt offen nachfragen** — immer nur **wenige Fragen pro Runde**, in **Textform**, zu dem, was
   für ein gutes Setup noch unklar ist. Frag aktiv nach:
   - **Vergleichbarem:** *"Welches existierende Spiel/Produkt kommt dem am nächsten? Nenn mir Namen,
     dann kann ich Vergleiche/Referenzen suchen."*
   - **Beispielen/Material:** *"Hast du Bilder, Skizzen, Screenshots oder Links? Zieh sie gern in den Chat."*
   - **Konkretisierung:** *"Erklär mir den Teil X genauer — wie stellst du dir das vor?"*
4. **Iterieren** bis genug. Lieber ein paar kurze Runden als ein Frageblock.
5. **Entscheidungen konkret erklären, nicht abstrakt.** Musst du dem User einen technischen Trade-off
   erklären (z. B. „warum X **nicht** umsetzen"), **starte mit einem Beispiel aus seinem eigenen
   Material** (Code/Daten/Spalten) + einer **Analogie aus seiner Domäne**; abstrakte Prinzipien nur als
   kurze Ergänzung. (Meta-Lesson: `meta/lessons/technische-entscheidung-mit-beispiel-erklaeren.md`.)

## Wann `AskUserQuestion` (Auswahl) erlaubt ist — sparsam!
Nur, wenn **beides** zutrifft: es gibt **wenige, klar abgegrenzte Optionen** UND eine offene Frage
würde nur bremsen. Typischer Fall: **Plattform** (Web/Desktop/Mobile) oder eine reine Tech-Weiche.
**Default ist die offene Frage.** Keine langen Multiple-Choice-Batterien für kreative/inhaltliche Dinge
(Genre, Look, Mechanik, Story) — die offen erfragen.

## Interne Checkliste (im Gespräch abdecken, nicht abfragen wie ein Formular)
Du hast **genug**, wenn du ohne Raten beantworten kannst:
- **Was** wird gebaut (Vision + MVP-Scope), **für wen**.
- **Vergleichbares/Referenzen** (Namen, Bilder, Links — soweit vorhanden).
- **Tech/Plattform** (oder bewusst offen → du empfiehlst in Phase 1 das Einfachste).
- **Look & Feel** (Stil/Stimmung; bei Spielen: Genre, Perspektive, Core-Loop, Win/Lose).
- **Constraints** (Zeit, Performance, Sprache, Zielgruppe).
- **Erfolgskriterien** (woran erkennt man "fertig & gut" → wird zur Verifikation).

## Bewährte Muster aus den Talks (wörtlich nutzbar)
- **Interview-Haltung (V6):** Das Vorbild-Muster lautet: *„Ich baue X. Interroge mich zu den
  Anforderungen, damit ich nichts in meiner Vorab-Beschreibung vergesse."* — genau diese Rolle
  nimmst du ein: Anforderungen sind im User **latent**; du holst sie heraus.
- **Schlecht vs. gut:** ❌ „mach es besser / mach keine Fehler" · ✅ Domänen + Zielgruppe benennen,
  Outcome offen lassen, offene Antwortwege zulassen.
- **Design-Richtungen (V6, wörtlich):** *„Generiere VIER verschiedene Design-Richtungen als
  anklickbare HTML-Dateien (z. B. brutalist, Tokyo-night, Fintech-clean, verspielt) — ich schaue
  sie durch und gebe Feedback."* Bei UI-Projekten Standard, nicht Ausnahme. **Mit Sonnet 5:** jede
  Richtung als konkrete Vorgabe beschreiben lassen (Hintergrund-Hex / Akzent-Hex / Schrift + Einzeiler-
  Begründung), User wählt, dann nur diese bauen — sonst fällt Sonnet in eine Standard-Optik zurück.
  Dazu die Anti-Generik-Anweisung (keine Inter/Roboto/System-Fonts, keine Lila-Verläufe, keine
  Baukasten-Layouts): `references/prompting-claude-5.md` §8.
- **Pairwise bei Unentschlossenheit (V4):** Kann der User zwischen zwei Richtungen nicht wählen →
  paarweise vergleichen: „Welche der beiden ist besser **und warum**?" — liefert die Entscheidungs-
  gründe gleich mit (für `spec.md` notieren).

## Abschluss
Wenn genug: **explizit sagen** "Ich habe genug Input für die Spec", dann **eine kompakte
Zusammenfassung** zeigen und um Bestätigung/Korrektur bitten. Erst nach OK → Phase 1.

## Output dieser Phase
- **`spec.md`** (wird in Phase 1 in den Ordner geschrieben, Vorlage: `templates/spec.md.template`):
  Vision · Scope/MVP · Vergleiche/Referenzen · Tech · Look&Feel · Constraints · Erfolgskriterien.
- **Optional (UI-lastige Projekte):** 2–4 anklickbare **HTML-Design-Richtungen** generieren lassen,
  User wählt/kommentiert (ergonomischer als langes Markdown; Screenshots/Playwright möglich). Lokale
  HTML-Datei ist der Default; will der User einen **Link** zum Aufheben/Teilen, dieselbe Seite als
  **Artifact** veröffentlichen (`references/power-features.md` §9c — auf Pro/Max Präsentationsfläche, Feedback
  weiter im Chat). Bei größeren Mockup-Runden: `/design` (Artboard-Canvas).
