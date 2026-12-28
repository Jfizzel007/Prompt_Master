---
area: scaffold
tags: [datenschutz, sensible-daten, profil, anonymisierung, schluessel, cloud-vs-lokal, gate]
---

# Meta-Lesson: KI auf sensiblen Daten — Profil statt Rohdaten + Schlüssel dreifach schützen

- **Datum:** 2026-06-27
- **Lauf:** Datencheck-Pipeline — KI prüft strukturierte Daten gegen eine Checkliste
- **Signalquelle:** Selbst-Retro (Erfolg → Methodik)

## Was passierte
Eine KI sollte **sensible Daten** prüfen, ohne Datenschutz zu verletzen und ohne teure lokale
Hardware. Die Lösung war eine **Denkverschiebung**: Die KI braucht **nicht die Daten, sondern ein
Profil davon** (Spaltennamen + Füllgrade + wenige anonymisierte Beispiele = ein paar KB, nichts
Identifizierendes). Damit lösten sich **drei** Probleme auf einmal:
1. **Datenschutz** — keine Massendaten/PII verlassen den Rechner.
2. **Kosten/Hardware** — winziger Input → **Cloud-Claude reicht**, keine 10–20k-Lokal-Hardware (die
   bräuchte man nur für große Modelle auf großen *Daten* — genau das vermeidet der Profil-Ansatz).
3. **Qualität** — Cloud-Modell macht das semantische Mapping deutlich besser als kleine lokale.
Die **Arbeitsteilung**: *KI mappt* (Intelligenz, winziger Input) · *Code verifiziert deterministisch*
(bleibt lokal, sieht die echten Daten) — ein Treue-Gate, das jede KI-Aussage gegen die Daten prüft.
Der **De-Anonymisierungs-Schlüssel** (`SCHLUESSEL.json`) wurde **dreifach** geschützt:
`permissions.deny Read` (Agent kann ihn nicht mal in den Kontext laden) + **gitignore** + **Smoke-Test
verifiziert „nicht getrackt"**.

## Ursache
Die Methodik kannte Datenschutz-Guardrails (`agent-haertegrad-nach-zweck`, `permissions.deny`), aber
**nicht das Architektur-Muster** für „KI soll auf sensiblen Daten arbeiten": Default-Reflex ist „Daten
(anonymisiert) hochladen" oder „alles lokal mit Groß-LLM" — beides schlechter als **Profil-statt-Daten +
deterministische Verifikation lokal**.

## Künftig besser (konkrete Regel)
Wenn eine KI auf **sensiblen/großen Daten** arbeiten soll, frag zuerst: **„Was braucht die KI WIRKLICH —
die Daten oder nur ein Schema/Profil davon?"** Fast immer reicht ein **Profil** (Struktur + Statistik +
wenige anonymisierte Beispiele). Dann:
- **Profil statt Rohdaten** an die KI (klein, anonym) → Cloud ist ok, keine teure Lokal-Hardware nötig.
- **KI urteilt, Code verifiziert:** ein **deterministisches Gate** prüft jede KI-Aussage gegen die echten
  Daten (Anti-Halluzination), läuft lokal.
- **De-Anon-Schlüssel/Secret dreifach schützen:** `permissions.deny Read/Write` + `.gitignore` +
  Smoke-Test „nicht im Git". Nie in den KI-Kontext.
→ **Sofort-Fix-Kandidat:** kurzer Guardrail-Absatz „KI auf sensiblen Daten: Profil statt Rohdaten +
Schlüssel dreifach schützen" in `references/phase-1-scaffold.md` (verweist auf [[agent-haertegrad-nach-zweck]]).

Verknüpft: [[index]] · [[agent-haertegrad-nach-zweck]] · [[fachwissen-seed-ehrlich-markieren]]
