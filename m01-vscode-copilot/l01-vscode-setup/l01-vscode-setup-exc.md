# Lab 1.1 - Übung: VS Code Konfiguration und Erweiterungen

**Dauer:** ca. 30 Minuten
**Ändert die TeamBoard-Projektbasis?** Nein - Setup-Übung, kein Projektcode.

## Ausgangslage

Du startest mit einer Standard-VS-Code-Installation ohne kursspezifische Konfiguration.

## Vorbereitung

- VS Code ist installiert und startet fehlerfrei.
- Ein leerer Ordner `vscode-setup-uebung/` liegt lokal bereit.

## Aufgaben

1. Installiere die vier Kurs-Erweiterungen: ESLint, Prettier, Docker, GitLens.

> **GitHub Copilot ist nicht darunter:** Seit VS Code 1.138 ist Copilot fest eingebaut, eine Installation über den Marketplace schlägt fehl. Klickt stattdessen unten rechts in der Statusleiste auf das Copilot-Symbol und meldet euch am GitHub-Konto an. Das genügt für Lab 1.2.
2. Öffne den Ordner `vscode-setup-uebung/` in VS Code und setze zwei Einstellungen für diesen Arbeitsbereich: `Strg+,` (Mac `Cmd+,`), oben den Reiter **Arbeitsbereich** wählen, dann
   - nach `format on save` suchen und **Editor: Format On Save** anhaken,
   - nach `default formatter` suchen und **Editor: Default Formatter** auf *Prettier - Code formatter* stellen.

   VS Code legt dabei die Datei `.vscode/settings.json` selbst an - sieh sie dir danach im Explorer an.

> **Warum Arbeitsbereich und nicht Benutzer:** Nur Arbeitsbereich-Einstellungen landen in `.vscode/settings.json` und damit im Projekt. Wer den Ordner später öffnet, formatiert automatisch gleich.
3. Lege eine Datei `beispiel.js` mit inkonsistenter Formatierung an (z. B. unterschiedliche Einrückung) und speichere sie mit `Strg+S` (Mac `Cmd+S`). Beobachte, was passiert.
4. Öffne ein VS-Code-Terminal und führe `node -v`, `git --version`, `docker --version` aus. Notiere die Ausgaben.

## Checkpoint

- `beispiel.js` wird nach dem Speichern automatisch von Prettier formatiert.
- Alle drei Versionskommandos liefern eine Versionsnummer statt eines Fehlers.

## Abschlusskriterien

- `.vscode/settings.json` existiert mit den genannten zwei Einstellungen.
- Formatierung greift nachweislich beim Speichern.

## Fallback

Falls Docker Desktop noch nicht installiert ist: fahre mit den übrigen Aufgaben fort und installiere Docker bis spätestens Modul 10 (Tag 3) nach - das Modul beginnt mit einem erneuten Setup-Check.
