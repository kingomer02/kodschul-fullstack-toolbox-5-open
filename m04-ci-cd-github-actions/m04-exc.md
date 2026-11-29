# Transfer-Übung Modul 4 - Übung: CI-Pipeline unter Realbedingungen testen

**Dauer:** ca. 20 Minuten
**Ändert die TeamBoard-Projektbasis?** Ja - schließt den Tag-1-Meilenstein (HTML-Grundgerüst + funktionierende CI) ab.

## Ziel

Die CI-Pipeline aus Lab 4.1/4.2 nicht nur einmal grün sehen, sondern bewusst durch einen Fehlerfall führen und wieder reparieren - das ist der Alltag, den die Pipeline abfangen soll.

## Ausgangslage

- `.github/workflows/ci.yml` mit `lint`- und `build`-Schritt aus Lab 4.2 liegt auf `main`.

## Aufgaben

1. Erstelle einen neuen Branch `feature/ci-badge`.
2. Ändere versehentlich (absichtlich) `"lint": "exit 1"` in `package.json`, committe und pushe. Öffne einen PR und beobachte den roten Check. **Sieh dir den Merge-Button an:** Lässt GitHub den Merge trotzdem zu?
3. Lege eine Regel an, die den Merge bei rotem Check sperrt: `Settings` → links `Rulesets` → `New ruleset` → `New branch ruleset`. Name `main schützen`, **`Enforcement status` von `Disabled` auf `Active` umstellen**, unter `Target branches` → `Add target` → `Include default branch`, Haken bei **`Require status checks to pass`**, dort über `Add checks` den Check `build` hinzufügen, `Create`. Zurück zum PR: Der Merge ist jetzt gesperrt.

> **Beim Speichern** fragt GitHub zur Sicherheit noch einmal nach (`Confirm access`): per GitHub-Mobile-App, Authenticator-App oder Passwort. Haltet das bereit.

> **Warum die Regel:** Ein roter Check allein sperrt nichts - GitHub zeigt die Warnung, der Merge-Button bleibt aber aktiv. Erst die Regel macht aus der Ampel eine Schranke. In echten Projekten ist genau das der Sinn der Pipeline.
4. Setze das Lint-Skript im selben Branch wieder auf einen erfolgreichen Zustand zurück (z. B. `"echo \"lint ok\""`), committe erneut, push - beobachte den grünen Check und den wieder freigegebenen Merge-Button.
5. Ergänze im Root-`README.md` einen Abschnitt "CI Status" mit einer Badge-Zeile: `![CI](https://github.com/<user>/teamboard/actions/workflows/ci.yml/badge.svg)`.
6. Merge den PR. Achte auf den Titel des PR: Bei „Squash and Merge“ wird er zur Commit-Nachricht auf `main`.
7. Stelle die Regel danach wieder auf `Disabled` (`Settings` → `Rulesets` → `main schützen` → `Enforcement status`).

> **Warum wieder ausschalten:** Die Regel gilt auch für direkte Pushes. Solange sie aktiv ist, lehnt GitHub jeden `git push` auf `main` ab (`GH013: Repository rule violations found ... Required status check "build" is expected`) - jede Änderung müsste dann über einen Pull Request laufen. In echten Projekten ist genau das gewollt. Im Kurs pushen wir in den nächsten Modulen direkt auf `main`, deshalb schalten wir sie hier wieder aus.

## Checkpoint

- Der PR zeigt in seiner Historie sowohl einen roten als auch einen grünen Check.
- `main` enthält nach dem Merge die CI-Badge-Zeile im README.

## Abschlusskriterien

- Tag-1-Ergebnis ist vollständig: HTML-Grundgerüst, vollständiger GitHub-Workflow, funktionierende und nachweislich fehlerempfindliche CI-Pipeline.

## Fallback

Falls der Check dauerhaft rot bleibt: lokal `npm run lint` und `npm run build` ausführen, um den Fehler außerhalb von GitHub Actions zu reproduzieren, bevor erneut gepusht wird.
