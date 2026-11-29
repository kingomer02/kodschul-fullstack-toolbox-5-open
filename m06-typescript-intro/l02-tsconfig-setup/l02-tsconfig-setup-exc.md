# Lab 6.2 - Übung: `tsconfig.json`-Setup

**Dauer:** ca. 25 Minuten
**Ändert die TeamBoard-Projektbasis?** Ja - das Backend erhält ein echtes TypeScript-Build-Setup.

## Ausgangslage

`backend/package.json` mit `typescript`/`@types/node` als `devDependencies` existiert (Lab 5.2).

## Aufgaben

1. Erzeuge im `backend/`-Ordner eine `tsconfig.json` mit `npx tsc --init` und sieh dir an, was darin steht. **Ersetze danach den gesamten Inhalt** durch diese Kursvorlage:

   ```json
   {
     "compilerOptions": {
       "target": "ES2022",
       "module": "commonjs",
       "rootDir": "src",
       "outDir": "dist",
       "strict": true,
       "esModuleInterop": true,
       "skipLibCheck": true,
       "lib": ["ES2022"]
     },
     "include": ["src/**/*"]
   }
   ```

> **Warum ersetzen statt anpassen:** `tsc --init` erzeugt eine allgemeine Vorlage mit Optionen wie `verbatimModuleSyntax` und `types: []`. Passt man darin nur `target`, `module`, `rootDir` und `outDir` an, läuft dieses Lab noch durch - ab Modul 14 scheitert dann aber `import express from "express"` (`error TS1259`). `"lib": ["ES2022"]` lässt die Browser-Typen weg: Ein Node-Backend braucht sie nicht, und in Lab 8.1 würde eure Klasse `Notification` sonst mit dem gleichnamigen Browser-Typ kollidieren (`TS2300: Duplicate identifier`).
2. Lege `backend/src/index.ts` mit einer einzeiligen `console.log("TeamBoard backend starting...")` an.
3. Ergänze in `backend/package.json` die Skripte `build` (`tsc`) und `start` (`node dist/index.js`).
4. Führe `npm run build` und danach `npm run start` aus und prüfe die Ausgabe.
5. Ersetze in `backend/package.json` die Platzhalter-Skripte aus Modul 4 (`"lint": "echo ..."`, `"build": "echo ..."`) durch `"lint": "tsc --noEmit"` und `"build": "tsc"`. **Ergänze dann in `.github/workflows/ci.yml` bei den Schritten `npm ci`, `npm run lint` und `npm run build` jeweils `working-directory: backend`**, committe und pushe, und prüfe im Actions-Tab, dass die Pipeline weiterhin grün ist.

> **Warum `working-directory` nötig ist:** Die Skripte werden in `backend/package.json` ersetzt, der Workflow aus Modul 4 läuft aber im Wurzelverzeichnis. Ohne die Ergänzung prüft die Pipeline weiterhin die Platzhalter und bleibt grün, ohne TypeScript je kompiliert zu haben - der schlimmste Fall, weil er wie Erfolg aussieht.

## Checkpoint

- `dist/index.js` wird nach `npm run build` erzeugt.
- `npm run start` gibt die erwartete Konsolenzeile aus.

## Abschlusskriterien

- `backend/dist/` ist über `.gitignore` vom Commit ausgeschlossen (nur `src/` wird versioniert).

## Fallback

Bei Unsicherheit über einzelne `tsconfig`-Optionen: die vom Trainer bereitgestellte Referenz-`tsconfig.json` als Vorlage übernehmen und einzelne Werte gezielt anpassen statt alles neu zu tippen.
