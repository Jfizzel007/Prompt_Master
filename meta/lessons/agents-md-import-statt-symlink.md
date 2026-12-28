---
area: scaffold
tags: [agents-md, claude-md, codex, import, windows, symlink, multi-agent-repo]
---

# Meta-Lesson: AGENTS.md wird nicht gelesen — auf Windows per `@AGENTS.md`-Import in die CLAUDE.md holen

- **Datum:** 2026-09-07
- **Lauf:** Selbst-Update (Fund: untracked `AGENTS.md` im Prompt-Master-Repo, eine Codex-Variante der
  CLAUDE.md mit „Du (Codex) bist der Prompt Master")
- **Signalquelle:** Smoke-Test-artiger Fund + Doku-Prüfung

## Was passierte
Im Repo lag eine `AGENTS.md`, offenbar für einen Codex-Test angelegt. Claude Code **liest `CLAUDE.md`, nicht
`AGENTS.md`** (Doku wörtlich). Zwei parallele Instruktionsdateien driften auseinander; die Codex-Fassung hat die
Korrekturen dieses Updates nicht.

## Ursache
Verschiedene Agenten-CLIs erwarten verschiedene Dateinamen; ohne Brücke entstehen Dubletten.

## Künftig besser (konkrete Regel)
1. Soll ein Projekt für **mehrere Agenten** (Codex, Cursor …) gelten: **eine** Quelle `AGENTS.md` und eine
   `CLAUDE.md`, die mit `@AGENTS.md` als erster Zeile importiert + Claude-spezifische Absätze darunter.
   **Windows:** Symlink braucht Admin/Developer-Mode → Import ist der Weg. `/import` übernimmt einmalig.
2. Umgekehrt (Claude-first, wie hier): `AGENTS.md` **nicht** als Kopie pflegen; entweder löschen oder als
   dünne Datei, die auf `CLAUDE.md` verweist. Entscheidung liegt beim User (Datei ist untracked).
3. Scaffold-Smoke-Test: nach `AGENTS.md`/`.cursorrules` greppen und Dubletten melden.

Verknüpft: [[index]] · [[kopierte-bausteine-an-domaene-anpassen]]
