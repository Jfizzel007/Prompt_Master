---
area: general
tags: [watch, yt-dlp, whisper, video, preflight, werkzeug-drift, selbst-update]
---

# Meta-Lesson: `/watch` vor Video-Läufen selbst preflighten — der Skill-Preflight sieht die Drift nicht

- **Datum:** 2026-09-07
- **Lauf:** Selbst-Update (4 YouTube-Videos zu Claude Code / Fable 5.1)
- **Signalquelle:** Selbst-Retro (Werkzeug scheiterte zweimal, bevor es lief)

## Was passierte
`setup.py --check` meldete „ok", trotzdem schlugen alle vier Downloads fehl: **yt-dlp 2026.03 veraltet** (HTTP
403), **kein JS-Runtime** für YouTube (Node lag im PATH, yt-dlp wusste es nicht), und der **Groq-Whisper-Key war
abgelaufen** (401 `expired_api_key`) → drei Demo-Videos ohne Transkript, nur Frames. Untertitel des Talks kamen
trotz 403 an — das rettete den wichtigsten Teil.

## Ursache
Der Preflight prüft nur *Existenz* von Binaries und Key, nicht *Aktualität/Gültigkeit*. YouTube-Extraction
ändert sich monatlich; API-Keys laufen ab. Wer den Skill Monate nicht nutzt, startet mit toter Ausrüstung.

## Künftig besser (konkrete Regel)
1. Vor jedem Video-Lauf: `python -m pip install -U yt-dlp` + **Testdownload** eines kurzen Videos, *bevor*
   vier Läufe parallel starten.
2. Dauerhaft gefixt (2026-09-07): `~/.config/yt-dlp/config` mit `--js-runtimes node` und `--no-update`.
   Wenn Node fehlt: installieren oder `deno`.
3. Whisper-Key-Gültigkeit gehört dem User: bei 401 sofort melden (console.groq.com/keys), nicht weiterprobieren.
4. Fallback-Strategie bei fehlendem Transkript: **Frames an Subagenten** (Opus, je Video einer, `--resolution
   1024` für Bildschirmtext) mit Rückgabe-Vertrag Timeline · Feature-Liste · Kernbotschaft · Unsicher — hat
   für Produkt-Demos mit Overlay-Text sehr gut funktioniert (wörtliche TUI-Texte lesbar).
5. Eingebaut in `references/self-improvement.md` §Selbst-Update-Lauf Schritt 3.

Verknüpft: [[index]] · [[zeitgebundene-methodik-fakten-stempeln]]

## Nachtrag 2026-09-08
Neuer Groq-Key eingetragen, Whisper läuft. Test an einem der drei Demo-Videos: Whisper liefert bei
**Musik-only-Videos halluzinierte Fremdschrift** (hier Khmer) statt Stille — kein Werkzeugfehler, das
Video hat schlicht keine Sprache. Erkennungsmerkmal: unlesbare Segmente in exakt 30-s-Abständen. Dann
ist die Frame-Analyse die einzige Quelle; kein Re-Run nötig.
