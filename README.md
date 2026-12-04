# Faust – Zwischen damals und heute

Deutschprojekt von **Anna, Leonie & Claire** zu Johann Wolfgang von Goethes *Faust*.

[Website öffnen](https://patrickfischerksa.github.io/faust-claire-leonie-anna/) · [GitHub-Repository](https://github.com/PatrickFischerKSA/faust-claire-leonie-anna)

Die Website zeigt zwölf Rückblenden mit Zitaten, einen Projektfilm und einen Podcast zur Entstehung. Die Inhalte stammen aus der bereitgestellten HTML-Abgabe.

## Lokal ansehen

`index.html` im Browser öffnen. Alternativ im Projektordner einen lokalen Webserver starten:

```sh
python3 -m http.server 8000
```

Anschliessend http://localhost:8000 öffnen. Es sind kein Build, keine Installation und kein Backend erforderlich. Bilder und Podcast liegen lokal im Repository; der eingebettete YouTube-Film benötigt eine Internetverbindung.

## Auf GitHub hochladen

1. Ein leeres Repository auf GitHub erstellen, zum Beispiel `faust-claire-leonie-anna`.
2. Den **Inhalt dieses Ordners** hochladen. `index.html` muss direkt im Hauptverzeichnis des Repositorys liegen; den Ordner `assets` vollständig mitnehmen. Bei Upload über die Website gegebenenfalls ausgeblendete Dateien separat hinzufügen.
3. Commit speichern.

Alternativ im Projektordner mit Git hochladen:

```sh
git init -b main
git add .
git commit -m "Faust-Projekt für GitHub Pages vorbereiten"
git remote add origin https://github.com/DEIN-NAME/faust-claire-leonie-anna.git
git push -u origin main
```

## GitHub Pages aktivieren

Im Repository **Settings → Pages → Build and deployment** öffnen:

- **Source:** Deploy from a branch
- **Branch:** `main`
- **Folder:** `/ (root)`

Speichern. Nach der Bereitstellung wird dort der Link zur Website angezeigt. Alle lokalen Pfade sind relativ und funktionieren auch unter dem Unterverzeichnis eines GitHub-Pages-Projekts.

## Dateien bearbeiten

- `index.html`: Texte, Reihenfolge, Zitate und YouTube-Einbettung.
- `assets/css/styles.css`: Gestaltung und mobile Darstellung.
- `assets/images/rueckblende-01.png` bis `rueckblende-12.png`: Bilder in der Reihenfolge der Rückblenden.
- `assets/audio/podcast.mp3`: Podcast.
- `.nojekyll`: Direkte Auslieferung als statische Website.

Die eingebetteten Mediendaten wurden verlustfrei aus der Originaldatei ausgelagert. Die ursprüngliche HTML-Datei wird nicht zusätzlich benötigt. Export- und Bearbeitungsmarkierungen der ursprünglichen Umgebung wurden entfernt. Die Seite verwendet kein JavaScript, keine externen Schriftarten und keine lokale Datenspeicherung.

## Rechte

Dieses Paket vergibt keine neue Lizenz für die enthaltenen Projekttexte, Bilder, Film- oder Audioaufnahmen. Die vorhandenen Urheber- und Nutzungsrechte bleiben bestehen.
