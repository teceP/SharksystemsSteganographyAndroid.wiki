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
Gesucht werden kann mit mehreren Keywords. 


### Grundlegende Funktionsweise

Die Abstrakte Klasse SocialMedia funktioniert nach dem Prinzip eines Controllers. 
Die Klasse verwaltet folgende interne Klassenvariablen:
<br>
<br>
```private Token token``` verwaltet das für das posten notwendige OAuth2 Access-Token. Dies ist ein Authorization Porotokoll, welches es App-Entwickler erlaubt, nach Bestätigung des Nutzers für diesen auf seinen Account zuzugreifen und diesen zu bearbeiten. Es muss vor einen Post mit ```setToken(Token token)``` gesetzt werden. 
<br>
<br>
```private SocialMediaModel socialMediaModel``` verwaltet die Keywords und wann für das jeweilige Keyword das letzte mal gesucht wurde, um Overhead zu vermeiden. Dies geschieht in einer ```HashMap<String,Long>```. Es verwaltet außerdem die gefundenen Messages in einer ```List<String>```. Hierfür gibt es im Controller ```SocialMedia``` etliche unterschiedliche Getter und Setter (einzelne Funktionen werden später näher erläutert).
<br>
<br>
```protected List<SocialMediaListener> socialMediaListeners``` verwaltet die Observer, an die Änderungen im ```SocialMediaModel```gepublished werden sollen. Observer müssen das Interface ```SocialMediaListener``` Implementieren.
 Wird für ein in dem ```ScialMediaModel``` gespeichertes Keyword gesucht, wird der Zeitpunkt der letzten suche für dieses Keyword in dem ```SocialMediaModel```geupdated und an alle ```SocialMediaListener``` via ```updateSocialMediaLastTimeChecked(SocialMedia socialMedia, String keyword, long lastTimeChecked)```übergeben. 
<br> 
Wird eine Nachricht erfolgreich gefunden und entschlüsselt wird diese der ```List<String> message```des ```SocialMediaModel```hinzugefügt und die komplette ```List<String> message``` wird allen Observern via ```updateSocialMediaMessage(SocialMedia socialMedia, List<String> messages)```übergeben. Das beinhaltet nicht nur die neu gefundenen Nachrichten sondern auch sämtliche vorherigen Einträge in der MessageList. <br>
_Beispiel:_ Befindet sich in der message Liste bereits das Wort "Hund" und es wird die Nachricht "Katze" der message hinzugefügt wird an alle Observer eine Liste bestehend aus "Hund" und "Katze" übergeben. Wird nun ein weiteres Wort "Auto" gefunden wird eine Liste bestehend aus "Hund", "Katze" und "Auto" an alle Observer übergeben.


```public static final Integer DEFAULT_INTERVALL = 5```verwaltet das Such-Intervall in Minuten. Das bedeutet das nach 5 Minuten für jedes Keyword im ```SocialMediaModel```neu gesucht wird.
<br>
<br>

### Abstraktionen
Die jeweiligen Abstraktionen (Reddit und Imgur) beinhalten bzw. verwalten die Social Media abhängigen Verbindung-Services. Reddits Subscription-Service ist hierbei die Klassenvariable ```private RedditSubscriptionDeamon redditSubscriptionDeamon```. Analog dazu verwaltet Imgur einen Subscription-Service in der Klassenvariable ```private ImgurSubscriptionDeamon imgurSubscriptionDeamon```.

      
### Unterstützte Implementationen
Reddit und Imgur werden unterstützt.

### Authentifizierung
Zur Authentifizierung bieten Reddit und Imgur den OAuth2-Flow an.
Dieser wird in [RFC6749](https://tools.ietf.org/html/rfc6749) beschrieben.

Die Funktionen ```authorize()```, ```token()``` und ```refresh()``` müssen für jeden
Provider (Reddit, Imgur, ...) implementiert werden. 
Da die Provider unterschiedliche Parameter erwarten und senden ist es nicht möglich eine Implementierung für alle zu schreiben.

* authorize() -> Nutzer Autorisieren und somit den Token bekommen
* token() -> Mit dem Token von authorize() den Access Token anfordern. Mit diesem kann der Nutzer die Endpunkte der jeweiligen API ansprechen
* refresh() -> Wenn der Access Token abgelaufen ist (meistens 60 Minuten), kann mit der Methode ein neuer Token, ohne erneute Anmeldung, verlangt werden 

Wird ein weiterer Provider gewünscht, reicht es, muss die absrakte Klasse ```BasicAbstractAuthStrategy``` erweitert werden.
In der Klasse befindet sich ein Objekt der Klasse ```ÀuthInformation```. In diesem Objekt können alle Parameter untergracht werden,
welche typischerweise während des OAuth2-Flows benötigt werden.
Die drei oben genannten Methoden sind bereits in dieser Klasse definiert, sind jedoch ebenfalls abstrakt und müssen zwingend implementiert werden. Sie werden für den OAuth2-Flow auf jeden Fall benötigt.

Des weiterem befinden sich folgende Methoden in dieser abstrakten Klasse:
* applyTokenInformation() -> Das TokenInformation Objekt wird in den SharedPreferences (als Json-String) persistiert
* getTokenInformation() -> Gibt das gespeicherte TokenInformation für ein Provider/Netzwerk zurück
* clearTokens() -> Löscht alle TokenInformation Objekte aus den SharedPreferences

Da hier praktisch 1:1 das OAuth2 Verfahren benutzt wird, können alle Informationen zu den verschiedenen Tokens, Methoden, Parametern etc. in dem entsprechenden [RFC6749](https://tools.ietf.org/html/rfc6749) gefunden werden.

# ImageSteg
Diese Klasse (nebst Unterklassen) dient zur steganographischen Verschlüsselung von Nachrichten in Bildern. Nachrichten werden bei der Enkodierung als Bytearray überreicht und bei der Dekodierung als solches zurückgegeben, ihr Inhalt spielt keine Rolle.

## Unterstützte Formate
Unterstützt wird ausschließlich das Format PNG mit einer Bittiefe von 24 oder 32 (siehe [Erklärungen LINK](#erklaerungen)).

## Verwendeter Algorithmus
Der zur verschlüsselung verwendete Algorithmus wurde im Rahmen des zugehörigen Projekts [LINK](link zu PC-Repository) entwickelt, seine Funktionsweise wird hier [(RandomLSB)](https://github.com/enricoDec/ProjektStudiumSteganography/wiki/RandomLSB-base-logic) erklärt.

## Verwendung des Seeds
Die Methoden `decode(...)` und `encode(...)` können jeweils mit oder ohne Übergabe eines Seeds verwendet werden. Der Seed beeinflusst die Auswahl der für die Verschlüsselung verwendeten Pixel. Sein Wert (oder seine Nicht-Verwendung) muss also bei En- und Dekodierung übereinstimmen und kann daher als eine Art Passwort gesehen werden. Wird kein Seed explizit angegeben, verwendet ImageSteg stattdessen einen Standard-Seed.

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

Diese Option wird nur beibehalten, um die Unterschiede zur [PC-Version](Link zu PC-Version) dieses Projekts möglichst gering zu halten und eine eventuelle Erweiterung zu erleichtern. Sie hat aktuell keine Funktion, da teilweise oder vollständig transparente Pixel auf Android ohnehin nicht unterstützt werden können (siehe [Erklärungen LINK](#erklaerungen)).

### Bekannte Probleme
- Nicht alle PNG-Bilder können korrekt steganographisch verschlüsselt werden (siehe [Erklärungen LINK](#erklaerungen)).
- Die Verwendung teilweise oder vollständig transparenter Pixel ist nicht möglich (siehe [Erklärungen LINK](#erklaerungen)).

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
In diesem Projekt wird die native Android-Klasse "android.graphics.Bitmap" (Bitmap) genutzt, um Nachrichten in Bildern zu verstecken. Es können zwar viele Bildformate in ein Bitmap-Objekt gelesen werden, nach Bearbeitung kann dieses aber nur in die verlustfreien Formate PNG und WEBP_lossless geschrieben werden. Da wir WEBP im Rahmen dieses Projektes nicht verwendet haben, wird nur PNG unterstützt.

### Nur Farbtiefen von 24 und 32 Bit
Der verwendete Algorithmus bearbeitet Pixel im RGB-Farbraum. Er verlässt sich hierbei auf die Repräsentation eines Farbkanals als Byte. Farbtiefen unter 24 Bit verwenden eine andere Darstellung und werden daher nicht unterstützt.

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





### Use Case/Example Code

1. Steganographieren eines Bildes
Das Bild liegt vor in Form einer URI Pfads. Für komplettes Beispiel: siehe Beispiel App StegImageActivity
```
computeImage = (Button) findViewById(R.id.stegImageComputeStegButton);
computeImage.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                try {
                    //das byte[] steganographyArray wird berechnet
                    steganographyArray =  computeSteganographyArrayFromByteArray(getUriMimType(rawFileUri), getBytesFromUri(rawFileUri), messageEditText.getText().toString().getBytes());
                    if(getUriMimType(rawFileUri).equals("png")) {
                        setImageViewFromByteArray(steganographyArray, encodedImageView);
                    }
                    if(getUriMimType(rawFileUri).equals("gif")) {
                        setImageViewFromByteArray(steganographyArray, encodedGifImageView);
                    }
                } catch (BitmapInaccuracyException e) {
                    e.printStackTrace();
                    Toast.makeText(getStegImageActivity(), "This image will not work due to Bitmap inaccuracies", Toast.LENGTH_LONG).show();
                }
            }
        });
```

2. 