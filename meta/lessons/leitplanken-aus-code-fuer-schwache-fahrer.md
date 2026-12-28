---
area: scaffold
tags: [lokales-modell, kontext-oekonomie, guardrails, scorecard, identitaet]
---

# Meta-Lesson: Schwache Fahrer brauchen Leitplanken aus Code — Prosa-Regeln werden gewusst, aber nicht befolgt

- **Datum:** 2026-07-10
- **Lauf:** Fremdmodell-Prüfstand (Agents-A1 fährt das Claude-Code-Harness)
- **Signalquelle:** User-Feedback + Crash-Log + Tür-A-Testat

## Was passierte
Drei Ausfälle, ein Muster:
1. **Kontext-Crash:** CLAUDE.md-Regel „große Dateien nur ausschnittweise" war bekannt — der
   Fahrer schrieb sogar selbst einen Chunking-Plan — las dann trotzdem ~5.600 Zeilen am Stück
   → 123k Tokens → Tool-Call riss ab → „API Error". (Wissen ≠ Handeln.)
2. **Falscher Selbstbericht:** T3 verlangte „genau 3 Sätze"; Ergebnis hatte 2, gemeldet wurde
   PASS („3 Sätze ✓") — die Satzzählung wurde nie ausgeführt, mein Selbst-Check-Befehl im
   Aufgabenblatt deckte das Kriterium nicht ab.
3. **Identität:** CLAUDE.md beschrieb beide Türen, sagte dem Leser aber nie „DU bist der
   Fahrer" → das Modell sprach von sich in der dritten Person und wartete auf „das lokale
   Modell". Auch: Settings-Empfehlung 64K stand nur in der Doku — real lief 124K.

## Ursache
Ich habe Regeln geschrieben, wie **ich** sie brauche (Prinzipien, Prosa). Ein kleines Modell
befolgt zuverlässig nur, was **mechanisch erzwungen oder trivial ausführbar** ist. Alles, was
Urteilskraft beim Befolgen verlangt (wann ist eine Datei „groß"? bin ich gemeint? habe ich
wirklich gemessen?), bricht unter Kontextdruck.

## Künftig besser (konkrete Regel)
Beim Scaffolden für schwache/fremde Fahrer jede kritische Regel durch **Mechanik** stützen:
- **Werkzeug statt Appell:** „nicht alles lesen" → Zerlege-Skript (deterministisch,
  selbstverifizierend) liegt bei; Regel nennt das Werkzeug + harte Zahlen (>300 Zeilen, max 200/Read).
- **Riegel statt Bitte:** Originale via `permissions.deny`; Überlauf-Politik „Stoppen"
  (laut scheitern schlägt still korrumpieren).
- **Messung statt Behauptung:** Selbst-Check-Befehle müssen JEDES zählbare Kriterium abdecken;
  Regel „Kriterium gilt erst mit Befehl + Zahl". Scorecard-Design „Selbstbericht ≠ Wahrheit,
  Tür A testiert" hat sich beim ersten Einsatz bewiesen → beibehalten.
- **Identität aussprechen:** CLAUDE.md braucht einen 🪪-Abschnitt „Du, der das liest, BIST der
  Fahrer (Ich-Form; ‚das lokale Modell' ist keine dritte Person)".
- **Settings-Drift einplanen:** empfohlene Runtime-Settings (Kontextlänge!) wo möglich im
  Verify-Skript prüfen oder als Checkliste mit Abhak-Gate führen — Doku allein driftet.
→ Einbau-Kandidat: `references/phase-1-scaffold.md` „Modus C" (zusammen mit
[[bruecke-reale-request-form-testen]]).

Verknüpft: [[index]] · [[bruecke-reale-request-form-testen]] · [[agent-haertegrad-nach-zweck]]
