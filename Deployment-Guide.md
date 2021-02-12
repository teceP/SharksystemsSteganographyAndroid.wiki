# Allgemein

## Einleitung

Diese Android Bibliothek bietet dem Nutzer die Möglichkeit Bilder im PNG Format steganographisch zu bearbeiten.
In dem Bild können geheime Informationen untergebracht werden, welche anschließend wahlweise auf (Stand 02.2021) Reddit oder Imgur automatisch hochgeladen werden können.

Des Weiteren ist es möglich, nach bestimmten, selbst definierbaren Hashtags/Keywords automatisch in einem selbst definierbaren Intervall zu suchen und so verborgene Nachricht zu finden und zu entschlüsseln.

## Steganographie
Es können Bilder des Formats PNG steganografisch bearbeitet werden. En- und Dekodieren von Nachrichten beliebiger Art werden von der Klasse `ImageSteg` übernommen. Ihre Funktionsweise und Verwendung wird [hier](https://github.com/teceP/SharksystemsSteganographyAndroid/wiki/ImageSteg) genauer erklärt.

## Social Media Dienste
Um die bearbeiteten Bilder zu verbreiten bieten sich Soziale Netzwerke sehr gut an. Auf den Netzwerken können Bilder hoch- und runtergeladen werden.
Durch die große Masse an Daten bzw. Bildern, welche tagtäglich hochgeladen werden, lassen sich steganographisch beabeitete Bilder besonders unauffällig verbreiten.

Es stehen Reddit als voll funktionsfähige Soziale Plattform zur Verfügung.
Für Imgur ist im Prinzip alles implementiert. Momentan scheitert es nur an einer einem 429 Error beim Versuch ein Bild publik zu machen.
Der Upload eines Bildes und die Suche funktionieren.

# Dependencies
AARs werden ohne Dependencys gebaut. Aus diesem Grund müssen die Librarys, die dieses Porjekt verwendet ebenfalls in die App importiert werden:
```
implementation 'com.google.code.gson:gson:2.8.6'
implementation("com.squareup.okhttp3:okhttp:4.9.0")
implementation 'commons-io:commons-io:2.6'
implementation 'com.fasterxml.jackson.core:jackson-core:2.10.1'
implementation 'com.fasterxml.jackson.core:jackson-databind:2.10.1'
```
Um Requests an die jeweiligen API's der Sozialen Netzwerke zu senden wurde OkHttp3 verwendet.
Zum Serialisierung und Deserialisierung wurde GSON bzw. Jackson verwendet


# Installation

## Repository

1. Klonen des Github-Repositories: ```git clone https://github.com/teceP/SharksystemsSteganographyAndroid.git```
2. Repository mit Android Studio öffnen
3. Im Gradle-Reiter auf das Gradle-Symbol drücken und ```gradlew assemble``` ausführen
4. Anschließend werden 2 Dateien unter ```your-path\SharksystemsSteganographyAndroid\app\build\outputs\aar``` erstellt: ```app-debug.aar``` ```app-release.aar```

Die ```app-release.aar``` kann nun in einem anderen Android Projekt als Dependency hinzugefügt werden.<br>
Dafür muss wie im Schritt [AAR in ein eigenes Projekt einbinden](https://github.com/teceP/SharksystemsSteganographyAndroid/wiki/Deployment-Guide#aar-in-ein-eigenes-projekt-einbinden) fortgefahren werden.

## Release

Eine bereits gebuildete .aar-Datei steht in den [https://github.com/teceP/SharksystemsSteganographyAndroid/releases](Releases) zur Verfügung.
[Direkter Downloadlink.](https://github.com/teceP/SharksystemsSteganographyAndroid/releases/download/v1.0/app-release.aar)<br>
Anschließend muss wie im Schritt [AAR in ein eigenes Projekt einbinden](https://github.com/teceP/SharksystemsSteganographyAndroid/wiki/Deployment-Guide#aar-in-ein-eigenes-projekt-einbinden) fortgefahren werden.<br>
Der Pfad ist mit dem Pfad zum Ordner zu ersetzen, in dem sich die .aar befindet.

## AAR in ein eigenes Projekt einbinden

Es wird vorausgesetzt, dass die Library als .aar-Datei vorhanden ist (siehe Schritt [Repository](https://github.com/teceP/SharksystemsSteganographyAndroid/wiki/Deployment-Guide#repository) oder [Release](https://github.com/teceP/SharksystemsSteganographyAndroid/wiki/Deployment-Guide#release)).

* File -> Project Structure -> Dependencies: Hier auf das im Bild markierte '+' drücken:
![](https://i.imgur.com/lFjkCsc.jpg)

* Jar-Dependency auswählen und den Ordner + "app-release.aar" als Path angeben:<br>
![](https://i.ibb.co/zRxkHQs/2img.jpg)

Anschließend mit OK und Apply bestätigen.

**WICHTIG:** [Vor der Benutzung müssen noch Dependencies eingebunden werden. ](https://github.com/teceP/SharksystemsSteganographyAndroid/wiki/Deployment-Guide#dependencies)<br>
Wurde dieser Schritt ausgeführt, kann die Library benutzt werden.

# Test Applikation

Eine Test Applikation, die diese Library verwendet existiert bereits und kann hier gefunden werden: [StegaExampleApp](https://github.com/robertd99/StegaExampleApp)<br>
Hier muss der Pfad in den dependencies zur .aar-Datei angepasst werden:<br>
![](https://i.imgur.com/gySYtik.jpeg)