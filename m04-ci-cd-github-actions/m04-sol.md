# Transfer-Übung Modul 4 - Lösung: CI-Pipeline unter Realbedingungen testen

## Aufgabe 1-2: Fehlerfall provozieren

```bash
git checkout -b feature/ci-badge
# package.json: "lint": "exit 1" setzen
git add package.json
git commit -m "test: temporarily break lint script"
git push -u origin feature/ci-badge
# PR öffnen, roten Check beobachten
```

Der Merge-Button bleibt trotz rotem Check aktiv - GitHub warnt nur.

## Aufgabe 3: Merge-Regel

`Settings` → `Rulesets` → `New ruleset` → `New branch ruleset`:

| Feld | Wert |
|---|---|
| Ruleset Name | `main schützen` |
| Enforcement status | `Active` (Voreinstellung ist `Disabled`) |
| Target branches | `Add target` → `Include default branch` |
| Regel | `Require status checks to pass` → `Add checks` → `build` |

Danach zeigt der PR den Merge als gesperrt, solange der Check rot ist.

## Aufgabe 4: Fehler beheben

```bash
# package.json: "lint": "echo \"lint ok\"" zurücksetzen
git add package.json
git commit -m "fix: restore lint script"
git push
# grünen Check beobachten, Merge ist wieder frei
```

## Aufgabe 5: Badge ergänzen

```md
## CI Status

![CI](https://github.com/<user>/teamboard/actions/workflows/ci.yml/badge.svg)
```

## Aufgabe 6: Merge

```bash
git add README.md
git commit -m "docs: add CI status badge"
git push
```

Auf GitHub: PR mergen ("Squash and Merge"). Der Titel des PR wird dabei zur Commit-Nachricht auf `main`.

## Aufgabe 7: Regel ausschalten

`Settings` → `Rulesets` → `main schützen` → `Enforcement status` auf `Disabled`. Sonst wird jeder direkte Push auf `main` abgelehnt:

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

## Grenzen

Der Fehlerfall wird hier bewusst provoziert - in echten Projekten sollte `"lint": "exit 1"` nie absichtlich auf `main` gepusht werden.
