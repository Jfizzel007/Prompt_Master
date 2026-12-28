---
area: scaffold
tags: [gate, determinismus, excel, office, binaer, bestand, openpyxl, verify]
---

# Meta-Lesson: Bei Office-/Binär-Bestand ein Struktur-Integritäts-Gate gegen die Original-Baseline bauen

- **Datum:** 2026-06-23
- **Lauf:** Checklisten-Werkzeug (Werkzeug-Agent um bestehende Excel-Checklisten, „Gehirn um Bestand")
- **Signalquelle:** Selbst-Retro (Erfolg → Methodik machen)

## Was passierte
Der Bestand waren **Excel-Dateien mit Bedeutungsträger im Format** (Farbcodierung rot/grau/grün =
Pflicht/optional/Verknüpfung, Zell-Kommentare als Feld-Legende). „Byte-identisch reproduzieren" (die
bisherige §2b-Determinismus-Regel) geht hier **nicht** — openpyxl schreibt die Datei neu. Ich habe
stattdessen **vor dem Schreiben jeglicher Doku**:
1. ein **Struktur-Integritäts-Gate** (`tools/xlsx_check.py`) gebaut: zählt Farbzellen + Kommentare und
   vergleicht sie **gegen das geschützte Original (`--baseline`)**, plus Platzhalter-Scan («…», `{{}}`);
2. einen **Roundtrip bewiesen** (Laden→Edit→Speichern → 164 Farbzellen/33 Kommentare unverändert).
Damit stand fest, dass Editieren die Datei nicht still zerstört — **bevor** PLAN/Commands/Agents darauf
aufbauten. Das Gate ist deterministisch (Exit 0/1) und direkt in `/gate` eingehängt.

## Ursache
`references/phase-1-scaffold.md` §2b kennt als billigen Verify nur **„Determinismus: existierenden Output
byte-identisch reproduzieren"**. Das passt für **text-/code-basierten** Bestand (z. B. die byte-identische
Brücke im Datenprüf-Agent), aber **nicht** für **binäre/Office-Artefakte** (Excel/Word/PDF), bei denen
Byte-Identität unmöglich ist, eine **Struktur-/Eigenschafts-Treue** gegen die Baseline aber sehr wohl
prüfbar ist (Farben, Kommentare, Blätter, Verknüpfungen, Pflichtfelder).

## Künftig besser (konkrete Regel)
Ist der Bestand **binär/Office** (Excel/Word/PDF) mit bedeutungstragendem Format: **statt Byte-Identität
ein Struktur-Integritäts-Gate** bauen, das die editierte Datei gegen das **Original (`--baseline`)**
vergleicht (zähl-/eigenschaftsbasiert: Farb-/Stil-Zellen, Kommentare, Blätter/Abschnitte, Verknüpfungen;
+ Platzhalter-Scan für kundengerichtete Dateien). **Roundtrip vor der Doku beweisen.** Das ist die
Office-Variante derselben Idee „existierenden Output als Verify nutzen".
→ **Sofort-Fix-Kandidat:** §2b-Bullet „Determinismus als Gate" in `phase-1-scaffold.md` um den
Binär-/Office-Fall erweitern (Struktur-Integrität gegen Baseline statt Byte-Identität).

Verknüpft: [[index]] · [[gehirn-um-bestehende-pipeline-scaffold]] · [[verify-und-run-helfer-fuer-engine-projekte]]
