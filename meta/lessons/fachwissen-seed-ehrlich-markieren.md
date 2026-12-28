---
area: memory
tags: [wissensbasis, anti-halluzination, belegpflicht, seed, kundengerichtet, vault]
---

# Meta-Lesson: Kundengerichtetes Fachwissen als „Seed/unsicher" markieren statt im Scaffold zu erfinden

- **Datum:** 2026-06-23
- **Lauf:** Checklisten-Werkzeug (Wissensbasis für extern genutzte Checklisten)
- **Signalquelle:** Selbst-Retro (Erfolg → Methodik machen)

## Was passierte
Der Agent braucht **Domänen-Fachwissen**, das in
**kundengerichtete** Artefakte fließt — also belastbar sein muss. Beim Scaffolding kannte ich nur die
**mündliche Beschreibung**. Statt das als gesicherte Fakten
in die Wissensbasis zu schreiben (Halluzinations-Falle!), habe ich:
1. die Startseite `vault/branchen/<branche>.md` **explizit als `Status: Seed`** angelegt und **jede**
   Aussage als *(unsicher, Team-Wissen)* markiert;
2. eine **Beleg-Pflicht** als harten Guardrail verankert (jede Fachaussage mit Quelle **oder** als
   unsicher markiert; unbelegtes fließt **nicht** in Kunden-Listen);
3. einen `reviewer` gebaut, der **unbelegte** Behauptungen auf FAIL setzt, und `/branche`//`/system` als
   On-Demand-Recherche, die den Seed später **belegt** (Status → `belegt`).
So baut das Scaffold **kein** erfundenes Wissen ein, verliert aber das Team-Wissen auch nicht.

## Ursache
`references/phase-3-memory.md` beschreibt den Vault-Aufbau generisch, hat aber keine Regel für den Fall
**„Wissensbasis speist kundengerichteten/belastbaren Output"**. Default wäre gewesen, die User-Beschreibung
als Fakt zu notieren — bei Fachthemen ein echtes Risiko. Ergänzt die Härtegrad-Lesson
([[agent-haertegrad-nach-zweck]], „hart=kundengerichtet, nichts erfinden") um den **konkreten
Vault-Mechanismus**.

## Künftig besser (konkrete Regel)
Speist eine Wissensbasis **kundengerichteten/belastbaren** Output: (1) **Beleg-Pflicht** je Seite
(Quelle **oder** *unsicher*-Markierung), (2) seed-Wissen (mündlich/Team) mit **`Status: Seed`** + Datum
kennzeichnen, nie als Fakt, (3) ein **Belegtheits-Check im Review-Gate** (unbelegt = FAIL), (4) ein
**On-Demand-Recherche-Command**, der Seeds zu `belegt` hebt. Nichts erfinden — lieber „unsicher" als eine
plausible Erfindung.
→ **Sofort-Fix-Kandidat:** kurzer Absatz „Wissensbasis für belastbaren Output: Beleg-Pflicht + Seed-Markierung"
in `references/phase-3-memory.md` (verweist auf [[agent-haertegrad-nach-zweck]]).

Verknüpft: [[index]] · [[agent-haertegrad-nach-zweck]]
