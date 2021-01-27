Welcome to the SharksystemsSteganographyAndroid wiki!

SharksystemsSteganographyAndroid ist ein Projekt zum verstecken, veröffentlichen und finden von Nachrichten in sozialen Netzwerken.
Die Bibliothek enthält Java-Klassen speziell für Android und ist nicht lauffähig auf der Java RE. Für die Java Version check hier:
LINK
<br>
<br>
Die Bibliothek enthält:
*  Interface ```Steganography``` zum verschlüssen von Nachrichten in Daten wie PNG Files.
* Abstrakte Klasse ```SocialMedia``` zum publishen, suchen und decoden der Nachrichten
*  fertige OAuth2 implementation für Reddit und Imgur
* Implementation zum persistieren der Keywords und dazugehörigen letzten gecheckten Zeitpunkt



## APIs


### SocialMedia
Diese abstrakte Klasse ```SocialMedia``` dient zum posten, suchen und decoden der gefundenen Nachrichten in sozialen Netzwerken. Gefundene Nachrichten werden ```SocialMediaListener```, welche sich bei dem jeweiligen ```SocialMedia``` als Observer geadded haben übergeben.
Gesucht werden kann mit mehreren Keywords. Diese können seperat oder als Map dem SocialMedia übergeben werden.
Zum Posten auf ein soziales Netzwerk werden ```byte[]```, der dazugehörige Datentyp und das Keyword unter dem gepostet werden soll, sowie ein Token für die Authorization verwendet. 


### Grundlegende Funktionsweise

Zum Posten auf ein ```SocialMedia```muss zunächst eine berechtigung von der jeweiligen API eingeholt werden. Das passiert hier mit dem OAuth2 Protokoll. Der AccessToken muss nun dem ```SocialMedia``` via ```setToken(Token token)```übergeben werden. Somit ist die App berechtigt für den Nutzer ein Bild zu posten. 
Zum Posten wird dann an dem ```SocialMedia```die Funktion ```postToSocialNetwork(byte[] media, MediaType mediaType, String keyword)``` aufgerufen. 
<br>
<br>
Zum suchen auf einem sozialen Netzwerk wird kein Token benötigt. Hierfür wird die Funktion ```startSearch()``` verwendet. Hierbei wird nach abonnierten Keywords gefiltert.
<br>
<br>
Ein ```SocialMedia``` kann ein oder mehrere ```SocialMediaListener``` besitzen, diese werden in ```List<SocialMediaListener> socialMediaListeners ```verwaltet. SocialMediaListener müssen das Interface SocialMediaListener implementieren. Das Interface besitzt zwei Funktionen
```SocialMediaListener.updateSocialMediaMessage(SocialMedia socialMedia, List<String> message)``` und    
```SocialMediaListener.updateSocialMediaLastTimeChecked(SocialMedia socialMedia, String keyword, long lastTimeChecked)```.<br> Wird eine neue Nachricht gefunden und erfolgreich entschlüsselt wird sie der ```List<String> message```des jeweiligen ```SocialMedia```hinzugefügt und alle ```SocialMediaListener```des jeweiligen ```SocialMedia```werden mit der kompletten ```List<String> message```benachrichtigt.
Das beinhaltet auch sämtliche vorherigen Einträge in der MessageList und nicht nur die neu gefundene Message. <br>
_Beispiel:_ Befindet sich in der message Liste bereits das Wort "Hund" und es wird die Nachricht "Katze" der message hinzugefügt wird an alle SocialMediaListener eine Liste bestehend aus "Hund" und "Katze" übergeben. Wird nun ein weiteres Wort "Auto" gefunden wird eine Liste bestehend aus "Hund", "Katze" und "Auto" an alle Listener übergeben.
<br>
<br>
SocialMedia verwaltet die abonnierten Keywords in einer ```HashMap<String,Long>```. Der ```String``` beschreibt das Keyword, der ```Long``` beschreibt wann für dieses Keyword das letzte mal gesucht wurde um Overhead und doppelte Einträge zu vermeiden.
Ändert sich der Long Wert zu einem Keyword werden alle ```SocialMediaListener```benachrichtigt, dass für dieses Keyword sich der Long Wert verändert hat.
<br>
<br>
Die gefunden Messages werden in einer ```List<String> message``` verwaltet. Wird eine neue Nachricht hinzugefügt werden alle ```SocialMediaListener``` benachrichtigt.


       



### Unterstützte Implementationen
Reddit und Imgur werden unterstützt.

# Android

## ImageSteg
Diese Klasse (nebst Unterklassen) dient zur steganographischen Verschlüsselung von Nachrichten in Bildern. Nachrichten werden bei der Enkodierung als Bytearray überreicht und bei der Dekodierung als solches zurückgegeben, ihr Inhalt spielt keine Rolle.

### Unterstützte Formate
Unterstützt wird ausschließlich das Format PNG mit einer Bittiefe von 24 oder 32 (siehe [Erklärungen LINK](#erklaerungen)).

### Verwendeter Algorithmus
Der zur verschlüsselung verwendete Algorithmus wurde im Rahmen des zugehörigen Projekts [LINK](link zu PC-Repository) entwickelt, seine Funktionsweise wird hier [(RandomLSB)](https://github.com/enricoDec/ProjektStudiumSteganography/wiki/RandomLSB-base-logic) erklärt.

### Verwendung des Seeds
Die Methoden `decode(...)` und `encode(...)` können jeweils mit oder ohne Übergabe eines Seeds verwendet werden. Der Seed beeinflusst die Auswahl der für die Verschlüsselung verwendeten Pixel. Sein Wert (oder seine Nicht-Verwendung) muss also bei En- und Dekodierung übereinstimmen und kann daher als eine Art Passwort gesehen werden. Wird kein Seed explizit angegeben, verwendet ImageSteg stattdessen einen Standard-Seed.

### Konstruktor
Bei Erstellung eines Objektes der Klasse ImageSteg können dem Konstruktor zwei Optionen (Booleans) übergeben werden, deren Bedeutung nachfolgend erklärt wird. Die Nutzung des default-Konstruktors `ImageSteg()` entspricht `ImageSteg(useDefaultHeader = true, useTransparent = false)`.

#### boolean useDefaultHeader
>**kurz:**
>- 	`true`: der versteckten Nachricht wird ein (nicht zusätzlich verschlüsselter) Header 		>	hinzugefügt, die Methoden `decode(...)` und `isSteganographicData(...)` können bei der 		>	Entschlüsselung verwendet werden
>- 	`false`: die Nachricht wird unverändert verschlüsselt, bei der Dekodierung muss 			>	`decodeRaw(...)` verwendet werden. `isSteganographicData(...)` gibt immer `false` zurück.
Die versteckte Nachricht kann zusätzlich mit einem Header versehen werden, der die Identifikation dieses Projekts und die Länge der versteckten Nachricht beinhaltet. Um die Methoden `decode(...)` und `isSteganographicData(...)` bei der Dekodierung nutzen zu können, muss diese Option auf `true` gesetzt werden.

Die Inklusion eines Headers vermindert jedoch die Sicherheit der versteckten Nachricht. Sollte ein Angreifer den verwendeten Algorithmus kennen, muss er "lediglich" alle möglichen seeds (Datentyp long) durchgehen. Sobald er den Header lesen kann, ist auch der Rest der Nachricht korrekt extrahiert worden, selbst wenn die Nachricht zusätzlich verschlüsselt wurde.

Um dies zu vermeiden, kann auf den Header verzichtet werden. Zur Dekodierung muss dann allerdings die Methode `decodeRaw(...)` verwendet werden und die Länge der Nachricht (in Bytes) bekannt sein. Die Methode `isSteganographicData(...)` gibt bei einem so bearbeiteten Bild immer `false` zurück.

#### boolean useTransparent(aktuell ohne Nutzen):
>**kurz:**
>- 	aktuell ohne Auswirkungen (immer false), da die Verwendung transparenter Pixel auf Android 		zu Fehlern führt

Diese Option wird nur beibehalten, um die Unterschiede zur [PC-Version](Link zu PC-Version) dieses Projekts möglichst gering zu halten und eine eventuelle Erweiterung zu erleichtern. Sie hat aktuell keine Funktion, da teilweise oder vollständig transparente Pixel auf Android ohnehin nicht unterstützt werden können (siehe [Erklärungen LINK](#erklaerungen)).

### Bekannte Probleme
- Nicht alle PNG-Bilder können korrekt steganographisch verschlüsselt werden (siehe [Erklärungen LINK](#erklaerungen)).
- Die Verwendung teilweise oder vollständig transparenter Pixel ist nicht möglich (siehe [Erklärungen LINK](#erklaerungen)).

### Code-Beispiele ImageSteg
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
 
### Erklärungen

#### Ausschließliche Unterstützung von PNG
In diesem Projekt wird die native Android-Klasse "android.graphics.Bitmap" (Bitmap) genutzt, um Nachrichten in Bildern zu verstecken. Es können zwar viele Bildformate in ein Bitmap-Objekt gelesen werden, nach Bearbeitung kann dieses aber nur in die verlustfreien Formate PNG und WEBP_lossless geschrieben werden. Da wir WEBP im Rahmen dieses Projektes nicht verwendet haben, wird nur PNG unterstützt.

#### Nur Farbtiefen von 24 und 32 Bit
Der verwendete Algorithmus bearbeitet Pixel im RGB-Farbraum. Er verlässt sich hierbei auf die Repräsentation eines Farbkanals als Byte. Farbtiefen unter 24 Bit verwenden eine andere Darstellung und werden daher nicht unterstützt.

#### Ausschluss (teilweise) transparenter Pixel
In diesem Projekt wird die native Android-Klasse "android.graphics.Bitmap" (Bitmap) genutzt, um Nachrichten in Bildern zu verstecken. Sie dient als Android-Alternative zur Java-Klasse "java.awt.image.BufferedImage". Im Gegensatz zu letztgenannter verhält sich Bitmap beim Ändern von Pixeln jedoch unpräzise. Statt der gewünschten Pixelfarbe wird häufig ein Wert eingetragen, der dieser nur nahe kommt.

Dieses Verhalten ist von Android leider nicht dokumentiert. Durch Tests wurde herausgefunden, dass Wertänderungen wahrscheinlicher werden, wenn

- der Wert des Alpha-Kanals nicht 255 ist
- das Bild nicht den Farbraum sRGB besitzt

Im Rahmen der Tests wurden keine Ungenauigkeiten festgestellt, wenn diese beiden Bedingungen nicht zutreffen. Bei der Bearbeitung eines Bildes werden also folgende Schritte unternommen:

1. 	Vollständig oder teilweise transparente Pixel werden nicht verwendet 
2. 	Wenn ein Bild genutzt werden soll, dessen Farbraum nicht sRGB ist, wird dieser auf sRGB 		gesetzt
	- 	dafür wird API Level 29 benötigt. Sollte das Gerät dies nicht erfüllen, wird die 				Bearbeitung dennoch fortgesetzt
3. 	Wenn bei der Verschlüsselung Ungenauigkeiten festgestellt werden, wird die Bearbeitung 			abgebrochen und eine Exception geworfen.