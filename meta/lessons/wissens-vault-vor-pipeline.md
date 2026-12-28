---
area: intake
tags: [fachwissen, recherche, vault, wissen, belegpflicht, brief, haertegrad]
---

# Meta-Lesson: Bringt der User einen mechanik-lastigen Brief, ist das Fachwissen der eigentliche Auftrag

- **Datum:** 2026-09-08
- **Lauf:** Schreib-Coach (Python-CLI)
- **Signalquelle:** User-Korrektur im Intake

## Was passierte
Am Anfang stand ein detaillierter Projekt-Brief (Pipeline-Schritte, Schema, Checks, harte Regeln). Die
erste Einschätzung optimierte die Mechanik (LLM-Backend, PDF-Werkzeug, Validator). Im Intake zeigte sich:
Nicht die Pipeline, sondern das **Domänenwissen** ist der Kern. Daraufhin: Researcher-Lauf mit Belegpflicht
(19 Quellen, Status belegt/unsicher) → sechs Wissensseiten im Vault des Zielprojekts, **vor** dem Code;
Härtegrad auf „weicher Coach + zwei feste Regeln".

## Ursache
Ein Brief mit vielen technischen Details verführt dazu, ihn als Spec zu lesen. Der eigentliche Wert lag im
Wissen, das der Agent später beim Arbeiten mit dem User braucht — und das stand nirgends.

## Künftig besser (konkrete Regel)
1. Im Intake fragen: **„Was muss der Agent wissen, das er heute nicht weiß?"** Ist die Antwort Domänenwissen
   → Researcher-Lauf mit Belegpflicht **vor** dem Scaffold, Ergebnis als `vault/wissen/` mit Status je Aussage
   (Muster aus [[fachwissen-seed-ehrlich-markieren]], jetzt mit echter Recherche statt Seed).
2. Der Brief des Users ist Ideensammlung, nicht Spec — das explizit sagen und die Spec daraus ableiten, nicht
   übernehmen (hier: harte Regeln → Empfehlungen, zwei echte Guardrails bleiben; bestätigt
   [[agent-haertegrad-nach-zweck]]).
3. Kennt das Projekt noch keinen Datenbestand (hier: keine Ausgangsdokumente), wird das **Interview zum Bestand** der
   erste PLAN-Schritt und ein eigener Domänen-Command (`/profil`).

Verknüpft: [[index]] · [[fachwissen-seed-ehrlich-markieren]] · [[agent-haertegrad-nach-zweck]] · [[geliefertes-briefing-gegen-ordner-abgleichen]]
