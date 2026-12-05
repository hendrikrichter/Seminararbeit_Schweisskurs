# Seminararbeit Schweißkurs

Gemeinsames Repository zur Vorbereitung unserer Präsentation und für den laufenden Austausch zur Seminararbeit.

## Ordnerstruktur

- `slides/praesentation.md` – Hauptdatei der Präsentation im Marp-Markdown-Format
- `slides/assets/` – Bilder, Diagramme und Grafiken für die Folien
- `austausch/AUFGABEN.md` – Zeitplan, Meilensteine und Aufgabenliste
- `austausch/MEETINGS.md` – Notizen und Beschlüsse aus gemeinsamen Treffen
- `austausch/IDEEN.md` – Themenideen, Gliederungsentwurf, offene Fragen und Feedback
- `austausch/QUELLEN.md` – Sammlung von Fachliteratur, Normen, Web- und Bildquellen
- `export/` – Zielordner für lokal gerenderte Exporte (PDF, PPTX, HTML – wird über `.gitignore` nicht mit hochgeladen)

## Mit Marp arbeiten

### Option 1: Live-Vorschau in VS Code

1. In VS Code die empfohlene Erweiterung **Marp for VS Code** (`marp-team.marp-vscode`) installieren.
2. `slides/praesentation.md` öffnen und oben rechts auf das Vorschau-Symbol klicken.
3. Jede Folie wird durch `---` getrennt. Vortragsnotizen lassen sich als HTML-Kommentar `<!-- Notiz -->` direkt auf der jeweiligen Folie speichern.

### Option 2: Marp CLI im Terminal

Live-Vorschau im Browser mit automatischem Neuladen:

```bash
marp -w slides/praesentation.md
```

Exporte in den Ordner `export/` erzeugen:

```bash
marp slides/praesentation.md --pdf -o export/praesentation.pdf
marp slides/praesentation.md --pptx -o export/praesentation.pptx
marp slides/praesentation.md --html -o export/praesentation.html
```

## Git-Workflow für die Zusammenarbeit

Damit es beim parallelen Arbeiten möglichst keine Konflikte gibt, bitte immer vor dem Start den aktuellen Stand holen:

```bash
git pull
```

Nach eigenen Änderungen sauber speichern und hochladen:

```bash
git add .
git commit -m "Kurze Beschreibung der Änderung"
git push
```

Tipp: Wenn beide gleichzeitig an der Präsentation arbeiten, am besten vorher kurz absprechen, wer an welchen Folien oder Austausch-Dateien schreibt.

## Hinweis zur Sichtbarkeit

Dieses Repository ist **öffentlich**. Bitte keine privaten Kontaktdaten, Zugangsdaten, unveröffentlichten Prüfungsunterlagen oder urheberrechtlich geschützten Volltexte hochladen.
