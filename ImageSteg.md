[Diese Klasse](https://tecep.github.io/SharksystemsSteganographyAndroid/de/htw/berlin/steganography/steganography/image/ImageSteg.html) (nebst Unterklassen) dient zur steganographischen Verschlüsselung von Nachrichten in Bildern. Nachrichten werden bei der Enkodierung als Bytearray überreicht und bei der Dekodierung als solches zurückgegeben, ihr Inhalt spielt keine Rolle.

## Unterstützte Formate
Unterstützt wird ausschließlich das Format PNG mit einer Bittiefe von 24 oder 32 (siehe [Erklärungen](#Erklärungen)).

## Verwendeter Algorithmus
Der zur Verschlüsselung verwendete Algorithmus wurde im Rahmen des zugehörigen [Projekts](https://github.com/enricoDec/ProjektStudiumSteganography) entwickelt, seine Funktionsweise wird hier [(RandomLSB)](https://github.com/enricoDec/ProjektStudiumSteganography/wiki/RandomLSB-base-logic) erklärt, seine Implementation findet sich hier [(PixelBit)](https://tecep.github.io/SharksystemsSteganographyAndroid/de/htw/berlin/steganography/steganography/image/encoders/PixelBit.html).

## Verwendung des Seeds
Die Methoden `decode(...)` und `encode(...)` können jeweils mit oder ohne Übergabe eines Seeds verwendet werden. Der Seed beeinflusst die pseudorandomisierte Auswahl der für die Verschlüsselung verwendeten Pixel (siehe [Erklärungen](#Erklärungen)). Sein Wert (oder seine Nicht-Verwendung) muss also bei En- und Dekodierung übereinstimmen und kann daher als eine Art Passwort gesehen werden. Wird kein Seed explizit angegeben, verwendet ImageSteg stattdessen einen (festen) Standard-Seed.

## Konstruktor
Bei Erstellung eines Objektes der Klasse ImageSteg können dem Konstruktor zwei Optionen (Booleans) übergeben werden, deren Bedeutung nachfolgend erklärt wird. Die Nutzung des default-Konstruktors `ImageSteg()` entspricht `ImageSteg(useDefaultHeader = true, useTransparent = false)`.

### boolean useDefaultHeader
>**kurz:**
>- 	`true`: der versteckten Nachricht wird ein (nicht zusätzlich verschlüsselter) Header 		>	hinzugefügt, die Methoden `decode(...)` und `isSteganographicData(...)` können bei der 		>	Entschlüsselung verwendet werden
>- 	`false`: die Nachricht wird unverändert verschlüsselt, bei der Dekodierung muss 			>	`decodeRaw(...)` verwendet werden. `isSteganographicData(...)` gibt immer `false` zurück.
Die versteckte Nachricht kann zusätzlich mit einem Header versehen werden, der die Identifikation dieses Projekts und die Länge der versteckten Nachricht beinhaltet. Um die Methoden `decode(...)` und `isSteganographicData(...)` bei der Dekodierung nutzen zu können, muss diese Option auf `true` gesetzt werden.

Die Inklusion eines Headers vermindert jedoch die Sicherheit der versteckten Nachricht. Sollte ein Angreifer den verwendeten Algorithmus kennen, muss er "lediglich" alle möglichen seeds (Datentyp long) durchgehen. Sobald er den Header lesen kann, ist auch der Rest der Nachricht korrekt extrahiert worden, selbst wenn die Nachricht zusätzlich verschlüsselt wurde.

Um dies zu vermeiden, kann auf den Header verzichtet werden. Zur Dekodierung muss dann allerdings die Methode `decodeRaw(...)` verwendet werden und die Länge der Nachricht (in Bytes) bekannt sein. Die Methode `isSteganographicData(...)` gibt bei einem so bearbeiteten Bild immer `false` zurück.

### boolean useTransparent(aktuell ohne Nutzen):
>**kurz:**
>- 	aktuell ohne Auswirkungen (immer false), da die Verwendung transparenter Pixel auf Android 		zu Fehlern führt

Diese Option wird nur beibehalten, um die Unterschiede zur [PC-Version](Link zu PC-Version) dieses Projekts möglichst gering zu halten und eine eventuelle Erweiterung zu erleichtern. Sie hat aktuell keine Funktion, da teilweise oder vollständig transparente Pixel auf Android ohnehin nicht unterstützt werden können (siehe [Erklärungen](#Erklärungen)).

### Bekannte Probleme
- Nicht alle PNG-Bilder können korrekt steganographisch verschlüsselt werden (siehe [Erklärungen](#Erklärungen)).
- Die Verwendung teilweise oder vollständig transparenter Pixel ist nicht möglich (siehe [Erklärungen](#Erklärungen)).

## Code-Beispiele ImageSteg
Benutzung von ImageSteg unter Verwendung des **default constructors** (mit default header):
```java
// Variables
// -------------------------------------------------
byte[] message2Hide = "Hello World".getBytes();
byte[] imageFileAsByteArray = Files.readAllBytes(new File("/path/to/anImage.png").toPath());
Steganography steganography = new ImageSteg();
long seed = 1234L;  // optional, can be used to influence how the message is hidden in the image

// Encode
// -------------------------------------------------
byte[] steganographicImage = steganography.encode(imageFileAsByteArray, message2Hide);
// or byte[] steganographicImage = steganography.encode(imageFileAsByteArray, message2Hide, seed); // to use a custom seed

// Decode
// -------------------------------------------------
byte[] hiddenMessage = steganography.decode(steganographicImage);
// or byte[] hiddenMessage = steganography.decode(steganographicImage, seed); // if a custom seed was used
 ```
 
Benutzung von ImageSteg **ohne default header**:
 ```java
// No Header
/////////////////////////////////////////////////////

// Variables
// -------------------------------------------------
byte[] message2Hide = "Hello World".getBytes();
byte[] imageFileAsByteArray = Files.readAllBytes(new File("/path/to/anImage.png").toPath());
Steganography steganography = new ImageSteg(false, false);
long seed = 1234L;  // optional, can be used to influence how the message is hidden in the image

// Encode
// -------------------------------------------------
byte[] steganographicImage = steganography.encode(imageFileAsByteArray, message2Hide);
// or byte[] steganographicImage = steganography.encode(imageFileAsByteArray, message2Hide, seed); // to use a custom seed

// Decode
// -------------------------------------------------
int length = message2Hide.length; // must be known by decoding party
byte[] hiddenMessage = steganography.decodeRaw(length, steganographicImage);
// or byte[] hiddenMessage = steganography.decode(length, steganographicImage, seed); // if a custom seed was used
 ```
 
## Erklärungen

### Ausschließliche Unterstützung von PNG
In diesem Projekt wird die native Android-Klasse `android.graphics.Bitmap` (Bitmap) genutzt, um Nachrichten in Bildern zu verstecken. Es können zwar viele Bildformate in ein Bitmap-Objekt gelesen werden, nach Bearbeitung kann dieses aber nur in die verlustfreien Formate PNG und WEBP_lossless geschrieben werden. Da wir WEBP im Rahmen dieses Projektes nicht verwendet haben, wird nur PNG unterstützt.

Um Verwirrungen zu vermeiden, wird auch als Input-Format nur PNG akzeptiert. Dies ist jedoch eine Design-Entscheidung, mit wenigen Anpassungen in der Klasse [ImageIOAndroid](https://tecep.github.io/SharksystemsSteganographyAndroid/de/htw/berlin/steganography/steganography/util/ImageStegIOAndroid.html) könnte stattdessen eine Konvertierung in PNG vorgenommen werden.

### Nur Farbtiefen von 24 und 32 Bit
Der verwendete [Algorithmus](#Verwendeter-Algorithmus) bearbeitet Pixel im RGB-Farbraum. Er verlässt sich hierbei auf die Repräsentation eines Farbkanals als Byte. Farbtiefen unter 24 Bit verwenden eine andere Darstellung und werden daher nicht unterstützt.

### Auswahl der Pixel
Die Auswahl der Pixel geschieht separat von ihrer Enkodierung über sog. [Overlays](https://tecep.github.io/SharksystemsSteganographyAndroid/de/htw/berlin/steganography/steganography/image/overlays/package-summary.html). Diese lösen die Pixel aus ihren x-y-Koordinaten und repräsentieren sie als sequenzielle Folge, ähnlich einem Iterator. Diese Struktur ermöglicht die unkomplizierte [Erweiterung](#Erweiterungen) oder Veränderung der Pixelreihenfolge und -auswahl, ohne dass der enkodierende Algorithmus verändert werden muss.

Da eine Verschlüsselung in Pixeln mit sequenzieller Reihenfolge (z.B. zeilenweise von oben nach unten) das Auffinden einer versteckten Nachricht relativ einfach machen würde, werden die Pixel unter Verwendung eines Seeds pseudorandomisiert ausgewählt. Dies sorgt für eine recht gleichmäßige Verteilung veränderter Pixel im Bild.

Daraus entstehen zwei Vorteile:
- 	Da ein Pixel jeweils nur ein Bit repräsentiert und Inhalt sowie Format der Nachricht unbekannt sind, ist es beinahe unmöglich, die korrekte Reihenfolge ohne Kenntnis des Seeds zu bestimmen
- 	Statt an einer bestimmten Stelle im Bild viele Pixelveränderungen vorzunehmen, werden diese über das gesamte Bild verteilt. Dadurch wird es deutlich schwieriger, überhaupt zu erkennen, dass in dem vorliegenden Bild eine Nachricht versteckt ist

### Ausschluss (teilweise) transparenter Pixel
In diesem Projekt wird die native Android-Klasse "android.graphics.Bitmap" (Bitmap) genutzt, um Nachrichten in Bildern zu verstecken. Sie dient als Android-Alternative zur Java-Klasse "java.awt.image.BufferedImage". Im Gegensatz zu letztgenannter verhält sich Bitmap beim Ändern von Pixeln jedoch unpräzise. Statt der gewünschten Pixelfarbe wird häufig ein Wert eingetragen, der dieser nur nahe kommt.

Dieses Verhalten ist von Android leider nicht dokumentiert. Durch Tests wurde herausgefunden, dass Wertänderungen wahrscheinlicher werden, wenn

- der Wert des Alpha-Kanals nicht 255 ist
- das Bild nicht den Farbraum sRGB besitzt

Im Rahmen der Tests wurden keine Ungenauigkeiten festgestellt, wenn diese beiden Bedingungen nicht zutreffen. Bei der Bearbeitung eines Bildes werden also folgende Schritte unternommen:

1. 	Vollständig oder teilweise transparente Pixel werden nicht verwendet 
2. 	Wenn ein Bild genutzt werden soll, dessen Farbraum nicht sRGB ist, wird dieser auf sRGB 		gesetzt
	- 	dafür wird API Level 29 benötigt. Sollte das Gerät dies nicht erfüllen, wird die 				Bearbeitung dennoch fortgesetzt
3. 	Wenn bei der Verschlüsselung Ungenauigkeiten festgestellt werden, wird die Bearbeitung 			abgebrochen und eine Exception geworfen.

### Vereinfachtes Sequenzdiagramm für die Methode ImageSteg.encode(byte[] image, byte[] payload)
Dieses Diagramm entstammt dem zugehörigen [PC-Projekt](https://github.com/enricoDec/ProjektStudiumSteganography). Der einzige Unterschied besteht darin, dass die in der Grafik als "BuffImgEncoder" benannte Klasse in der Android-Version "BitmapEncoder" heißt.

![Sequenz Diagramm für den Aufruf der Methode ImageSteg.encode(image, payload)](https://user-images.githubusercontent.com/46007883/107373197-8ae1ac80-6ae6-11eb-85b5-76874fda98f1.png)

Beteiligte Interfaces / Klassen:
- [ImageSteg](https://tecep.github.io/SharksystemsSteganographyAndroid/de/htw/berlin/steganography/steganography/image/ImageSteg.html)
- [ImageStegIO](https://tecep.github.io/SharksystemsSteganographyAndroid/de/htw/berlin/steganography/steganography/util/ImageStegIO.html)
- [PixelCoordinateOverlay](https://tecep.github.io/SharksystemsSteganographyAndroid/de/htw/berlin/steganography/steganography/image/overlays/PixelCoordinateOverlay.html)
- [BitmapEncoder](https://tecep.github.io/SharksystemsSteganographyAndroid/de/htw/berlin/steganography/steganography/image/encoders/BitmapEncoder.html)

## Erweiterungen

### Erfolgreiche Bearbeitung teilweise transparenter Pixel
Ein Ansatz für die zuverlässige Bearbeitung teilweise transparenter Pixel wurde im Verlauf dieses Projekts nicht gefunden. Allerdings wurden lediglich native Android-Bibliotheken genutzt, die Verwendung externer Quellen kann möglicherweise Abhilfe schaffen.

Umfassende Tests gestalten sich schwer, da eine Android-Klasse das Test-Objekt ist. Diese sind jedoch im SDK nicht implementiert und nur bei Integrationstests auf dem Gerät (oder einem Emulator) verfügbar, was effiziente Unit-Tests erschwert.

### Ausschluss von Pixeln in (großen) Farbflächen
Eine mögliche Erweiterung dieses Moduls wäre der Ausschluss von Pixeln (größerer) gleichfarbiger Flächen. Hierfür müsste ein [Overlay](https://enricodec.github.io/ProjektStudiumSteganography/steganography/image/overlays/package-summary.html) erschaffen werden, dass solche Flächen erkennt und Pixel daraus nicht anbietet. Der jeweilige [Algorithmus](#Verwendete-Algorithmen) kann dabei unverändert bleiben.

Nachteile:
- Da weniger Pixel genutzt werden, sinkt die Kapazität des Bildes
- Der Prozess der Flächenidentifikation ist relativ aufwändig
- Die zusätzliche Option würde das Interface oder den Konstruktor verkomplizieren

Vorteil:  
Die steganographrische Bearbeitung wäre deutlich unauffälliger. Ohne diese Erweiterung können bestimmte steganalytische Verfahren dafür sorgen, dass einzelne Pixel erkannt werden können, die eine leicht andere Farbe haben als ihre direkten Nachbarn. Dadurch ist man zwar noch weit von der Entschlüsselung der versteckten Nachricht entfernt, ihre Anwesenheit würde jedoch bestätigt.
Sollten solche Farbunterschiede jedoch nur in Randbereichen von Flächen auftreten, in denen ein gewisser Farbverlauf ohnehin zu erwarten ist, wird es bedeutend schwerer, dies zu ermitteln.