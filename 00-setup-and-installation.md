# TeamBoard: Setup & Installation

Zentrale Checkliste für alles, was vor bzw. während Modul 1-10 installiert und verifiziert sein muss. Trainer prüfen dies vor Kursbeginn (siehe `02-plan.md`, Abschnitt "Environment and Trainer Preparation"); Teilnehmende führen die Verifikationsbefehle in Lab 1.1 (VS Code) und Lab 10.1 (Docker) selbst noch einmal aus.

## Vor Kursbeginn zu installieren

| Werkzeug                | Empfohlene Version       | Verifikationsbefehl         | Gebraucht ab |
| ----------------------- | ------------------------ | --------------------------- | ------------ |
| VS Code                 | aktuelle stabile Version | `code --version`            | Modul 1      |
| Git                     | aktuelle stabile Version | `git --version`             | Modul 2      |
| Node.js (LTS)           | 24.x oder 26.x LTS       | `node --version`            | Modul 5      |
| npm (kommt mit Node.js) | 11.x                     | `npm --version`             | Modul 5      |
| Docker Desktop          | aktuelle stabile Version | `docker --version`          | Modul 10     |
| GitHub-Account          | -                        | Login auf github.com prüfen | Modul 3      |

**Nur unter Windows zusätzlich:**

| Werkzeug | Zweck                  | Verifikationsbefehl |
| -------- | ---------------------- | ------------------- |
| WSL 2    | Docker-Desktop-Backend | `wsl --status`      |

## Wo es die Werkzeuge gibt

Jeweils von der offiziellen Seite laden und mit den vorgeschlagenen Einstellungen installieren. Auf Firmenrechnern sind dafür meist Administratorrechte nötig - in dem Fall die eigene IT vor Kursbeginn ansprechen.

| Werkzeug | Download | Hinweis |
| --- | --- | --- |
| VS Code | https://code.visualstudio.com/download | Windows: Option „Zu PATH hinzufügen“ aktiviert lassen |
| Git | https://git-scm.com/downloads | Windows: als Editor „Visual Studio Code“, als Standard-Branch „main“ wählen. macOS: `xcode-select --install` |
| Node.js | https://nodejs.org/en/download | LTS-Version, npm ist enthalten |
| Docker Desktop | https://www.docker.com/products/docker-desktop/ | Windows: vorher WSL 2 einrichten (PowerShell als Administrator: `wsl --install`, danach Neustart) |

Unter Windows geht es alternativ mit einem Befehl in PowerShell:

```powershell
winget install Git.Git OpenJS.NodeJS.LTS Microsoft.VisualStudioCode Docker.DockerDesktop
```

> Nach jeder Installation VS Code und alle Terminals schließen und neu öffnen. Erst dann finden sie die neuen Programme - sonst erscheint weiterhin „wird nicht erkannt“ bzw. „command not found“.

## Git einmalig einrichten

Ohne Name und E-Mail bricht der erste Commit ab (`Please tell me who you are`) - oder Git setzt beides aus Benutzer- und Rechnernamen zusammen, und genau so erscheint es später auf GitHub. Einmal pro Rechner:

```bash
git config --global user.name "Vorname Nachname"   # erscheint in jedem Commit
git config --global user.email "du@example.com"    # am besten die Adresse eures GitHub-Kontos
git config --global init.defaultBranch main        # neue Repos starten mit main statt master
git config --global core.editor "code --wait"      # Commit-Nachrichten in VS Code statt im Terminal-Editor vim
```

## VS Code-Erweiterungen

Installation über die Extensions-Ansicht (`Cmd+Shift+X` / `Ctrl+Shift+X`) oder Kommandozeile:

```bash
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
code --install-extension ms-azuretools.vscode-docker
code --install-extension eamodio.gitlens
```

> **GitHub Copilot wird nicht installiert.** Seit VS Code 1.138 ist Copilot eingebaut, `code --install-extension GitHub.copilot` schlägt fehl. Es genügt, sich in VS Code am GitHub-Konto anzumelden.

| Erweiterung                   | Gebraucht ab |
| ----------------------------- | ------------ |
| ESLint                        | Modul 6      |
| Prettier                      | Modul 1      |
| Docker                        | Modul 10     |
| GitLens                       | Modul 2      |
| GitHub Copilot / Copilot Chat (in VS Code ab 1.138 eingebaut, nur Anmeldung nötig) | Modul 1      |

## Vollständigkeits-Check (vor Modul 1)

```bash
code --version
git --version
node --version
npm --version
docker --version
```

Alle fünf Befehle müssen eine Versionsnummer liefern, keine Fehlermeldung ("command not found").

## Modulweise Installations-/Account-Bedarf

| Modul                     | Neu benötigt                                                                      |
| ------------------------- | --------------------------------------------------------------------------------- |
| 1 - VS Code/Copilot       | VS Code, GitHub-Konto mit Copilot-Zugang (Anmeldung, keine Installation)          |
| 2 - Git-Grundlagen        | Git                                                                               |
| 3 - GitHub                | GitHub-Account, Personal Access Token oder SSH-Schlüssel                          |
| 4 - CI/CD (Actions)       | keine zusätzliche Installation (GitHub Actions läuft in der Cloud)                |
| 5 - Node.js               | Node.js, npm                                                                      |
| 6 - TypeScript-Intro      | keine zusätzliche Installation (`typescript` wird per npm im Projekt installiert) |
| 7 - TypeScript-Grundlagen | keine zusätzliche Installation                                                    |
| 8 - TypeScript-OOP        | keine zusätzliche Installation                                                    |
| 9 - JS/TS-Puffer          | keine zusätzliche Installation                                                    |
| 10 - Container-Intro      | Docker Desktop, unter Windows zusätzlich WSL 2                                    |

## Fallback bei Installationsproblemen

- Node.js/npm: vom Trainer bereitgestellten npm-Cache/Mirror oder eine Cloud-IDE (z. B. Codespace) nutzen.
- Docker Desktop: Referenz-Umgebung des Trainers oder Cloud-Terminal mit vorinstalliertem Docker nutzen, lokales Setup parallel zur Pause reparieren.
- GitHub-Account: Falls nicht rechtzeitig verfügbar, gemeinsam im Repo einer anderen Kursperson arbeiten (als Collaborator) und den eigenen Stand lokal weiterführen.
