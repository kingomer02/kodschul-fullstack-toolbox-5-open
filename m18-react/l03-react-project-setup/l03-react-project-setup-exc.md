# Lab 18.3 - Übung: React-Projekt-Setup für TeamBoard

**Dauer:** ca. 45 Minuten
**Ändert die TeamBoard-Projektbasis?** Ja - ersetzt den statischen `frontend/`-Stand aus Modul 17 durch ein echtes Vite-React-TS-Projekt.

## Ausgangslage

- `frontend/index.html`, `frontend/styles/main.scss` (Modul 17) liegen vor.

## Aufgaben

1. Sichere `frontend/styles/main.scss` (z. B. per Kopie), da der Ordner gleich neu aufgesetzt wird.
2. Richte im `frontend/`-Ordner ein neues Vite-React-TS-Projekt ein (`npm create vite@latest frontend -- --template react-ts --eslint --no-immediate --no-interactive` - ggf. bestehenden Ordnerinhalt vorher sichern/löschen) und installiere die Abhängigkeiten sowie `bootstrap` und `sass-embedded` (`npm install bootstrap` und `npm install -D sass-embedded`).
3. Kopiere `main.scss` nach `frontend/src/styles/main.scss` und importiere sowohl Bootstrap-CSS als auch `main.scss` in `frontend/src/main.tsx`.
4. Übertrage `TicketCard` und `Column` aus Lab 18.2 nach `frontend/src/components/`.
5. Erstelle `frontend/src/data/sample-tickets.ts` mit Beispieldaten für alle drei Spalten.
6. Baue `App.tsx` so um, dass alle drei Spalten mit den passenden CSS-Klassen (`column todo`, `column in-progress`, `column done`) aus Modul 17 gerendert werden.
7. Starte `npm run dev` und prüfe, dass Farben, Rahmen und Kartenlayout aus Modul 17 weiterhin sichtbar sind.
8. Committe den neuen `frontend/`-Ordner (inkl. Entfernen der alten `gulpfile.js`/`index.html`, falls durch das neue Setup ersetzt).

> **Warum die drei Optionen bei `npm create vite`:** Ohne sie fragt das Werkzeug im Terminal nach dem Linter (vorausgewählt ist Oxlint) und ob es gleich installieren und starten soll. Wer zweimal Enter drückt, hat danach einen laufenden Dev-Server im Terminal, bevor Bootstrap installiert ist. `--eslint` passt zur ESLint-Erweiterung aus Lab 1.1, `--no-immediate` startet nichts, `--no-interactive` stellt keine Fragen.
>
> **Warum `sass-embedded`:** Vite kompiliert `.scss` nur, wenn ein Sass-Compiler im Projekt installiert ist - sonst bricht der Start mit `Preprocessor dependency "sass-embedded" not found` ab. Der Ordner wird in diesem Lab neu angelegt, eine frühere Installation aus Modul 17 ist darin nicht mehr vorhanden.
>
> **Ohne Sass aus Modul 17:** Wer Lab 17.4 nicht gemacht hat, lässt Aufgabe 1 und 3 für `main.scss` weg, importiert in `main.tsx` nur das Bootstrap-CSS und braucht `sass-embedded` nicht. Das Board funktioniert genauso, nur ohne die farbigen Spaltenrahmen.

## Checkpoint

- Das Board zeigt drei farbig umrandete Spalten mit den in Lab 18.2 gebauten `TicketCard`-Komponenten.

## Abschlusskriterien

- Es existiert kein Gulp-Build mehr im `frontend/`-Ordner - Vite übernimmt die Sass-Kompilierung direkt beim Start.

## Fallback

Falls Vite beim Einrichten in einem nicht-leeren Ordner abbricht: den vorhandenen `frontend/`-Inhalt vorübergehend in einen Ordner `frontend-static-backup/` verschieben, dann Vite im leeren `frontend/` einrichten.
