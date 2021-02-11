# Allgemein

## Einleitung

Diese Android Bibliothek bietet dem Nutzer die Möglichkeit Bilder im PNG Format stenographisch zu bearbeiten.
In dem Bild können geheime Informationen untergebracht werden, welche anschließend wahlweise auf (Stand 02.2021) Reddit oder Imgur automatisch hochgeladen werden können.

Des weiteren ist es möglich, nach bestimmten, selbst definierbaren Hashtags/Keywords automatisch in einem selbst definierbaren Intervall zu suchen und so verborgene Nachricht zu finden und zu entschlüsseln.

## Steganographie

**Todo Steganographie**

## Social Media Dienste
Um die bearbeiteten Bilder zu verbreiten bieten sich Soziale Netzwerke sehr gut an. Auf den Netzwerken können Bilder hoch- und runtergeladen werden.
Durch die große Masse an Daten bzw. Bildern, welche tagtäglich hochgeladen werden, lassen sich steganographisch beabeitete Bilder besonders unauffällig verbreiten.

Es stehen Reddit als voll funktionsfähige Soziale Plattform zur Verfügung.
Für Imgur ist im Prinzip alles implementiert. Momentan scheitert es nur an einer einem 429 Error beim Versuch ein Bild publik zu machen.
Der Upload eines Bildes und die Suche funktionieren.

# Dependencies
Um Requests an die jeweiligen API's der Sozialen Netzwerke zu senden wurde OkHttp3 verwendet.
Zum Serialisierung und Deserialisierung wurde GSON.

**Todo Png Dependencies**

# Installation

## Repository

1. Klonen des Github-Repositories: ```git clone https://github.com/teceP/SharksystemsSteganographyAndroid.git```
2. Repository mit Android Studio öffnen
3. Im Gradle-Reiter auf das Gradle-Symbol drücken und ```gradlew assemble``` ausführen
4. Anschließend werden 2 Dateien unter ```your-path\SharksystemsSteganographyAndroid\app\build\outputs\aar``` erstellt: ```app-debug.aar``` ```app-release.aar```
5. Die ```app-release.aar``` kann nun in einem anderen Android Projekt als Dependency hinzugefügt werden.

## ZIP-Ordner
