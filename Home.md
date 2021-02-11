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


### OAuthMainActivity

Der Flow ist in der OAuthMainActivity ausimplementiert. Funktionsfähig sind hierbei Reddit und Imgur. Um diese Vorimplementation zu nutzen muss die OAuthMainAcitvity via Intent aufgerufen werden, und ihr 2 Parameter via Extras übergeben werden.<br>
Der OAuthMainAcitvity muss mit dem Extra ```intent.putExtra("selectedNetwork",network);``` übergeben werden, um welches network es sich handelt. Hierbei ist der network string der Name des SocialMedias in Kleinbuchstaben.<br>
Ihr muss außerdem mitgegeben werden, welche Activity sie bei erfolgreicher Authenitifzierung aufrufen und das AccesToken übergeben soll.
Hierfür wird ```intent.putExtra("activityToCall", activityToCall);```verwendet.<br>
Die zu callende Activity erhält das Netzwerk, für welches dieses AccesToken gilt als String über das Extra ```selectedNetworkString = getIntent().getStringExtra("selectedNetwork");``` und den AccesToken über das Extra ```accesToken = getIntent().getStringExtra("accesToken");```. Dieses Kann dem SocialMedia via ```setToken(new Token(accesToken))``` übergeben werden um etwas hochzuladen

### Persistenz
Da nach einem Schließen der Anwendung die nicht konstanten Variablen der Klassen verloren gehen, müssen die Keywords auf denen ein Social Media subscribed wird persistiert werden. Um zu vermeiden das bereits heruntergeladene Bilder/Videos etc. mehrfach heruntergeladen werden, wird zu jeder Abfrage an die jeweilige API auch der Zeitpunkt der letzten Suchanfrage gespeichert. Das Format ist hierbei JSON. Da es nicht möglich ist aus der Library heraus auf den Internen Speicher eines Android Gerätes zuzugreifen, muss der Nutzer der Library ein Interface JSONPersistentHelper Implementieren, welches Android spezifische Funktionen für den Zugriff realisiert. Eine funktionierende Beispiel Implementation dieses Interfaces ist bereits vorhanden(schreiben eines Strings im JSON Format in eine .json Datei / lesen und Rückgabe dieser .json Datei in einem String im JSON Format). Das Interface funktioniert als Schnittstelle zwischen dem Android Gerät und der JSONPersistentManager Klasse. Die implementierende Klasse muss Zugriff auf den Context der Activity haben.
<br><br>
Der JSONPersistentManager ist der Controller und ermöglicht das lesen und schreiben der persistierten bzw. zu persistieren Daten für die Library Internen Klassen.
<br><br>
Der JSONPersistentManager muss zum Start der Anwendung ein JSONPersistentHelper via Setter übergeben bekommen!
Eine Vorimplementation(JSONPersistentWriter) ist für Android bereits vorhanden.
<br><br>
Verbesserungen: 
Zurzeit muss, wenn ein neues Keyword subscribed, removed etc. wird, diese Aktion einmal für das SocialMedia an sich durchgeführt werden und seperat für den JSONPersistentManager. Hier könnte man einen Setter für das SocialMedia setzen, der dies dann automatisch übernimmt, falls gewollt.


### Verbesserungen
Da in der Android Version nur PNGs funktionieren werden die Bytearrays, welche durch das SocialMedia gefunden werden, direkt and die BaseUtil übergeben und in der BaseUtil gedecoded.
Will man hier noch MP3 und ähnliches hinzufügen müsste man eine Fallunterscheidung der Datentypen hinzufügen.

# ImageSteg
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

### Use Case/Example Code

1. Steganographieren eines Bildes
Das Bild liegt vor in Form einer URI Pfads. Für komplettes Beispiel: siehe Beispiel App [StegImageActivity](https://github.com/robertd99/StegaExampleApp/blob/main/app/src/main/java/com/example/stegaexampleapp/StegImageActivity.java)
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
```
private byte[] computeSteganographyArrayFromByteArray(String mimeType, byte[] inputData, byte[] message) throws BitmapInaccuracyException {
        try {
            if(mimeType.equals("png")) {
                Log.i("no stegano img size", String.valueOf(inputData.length));

                Steganography steganography = new ImageSteg();
                return steganography.encode(inputData, message);

            }

        } catch (MediaNotFoundException e) {
            e.printStackTrace();
        } catch (UnsupportedMediaTypeException e) {
            e.printStackTrace();
        } catch (MediaCapacityException e) {
            e.printStackTrace();
        } catch (MediaReassemblingException e) {
            e.printStackTrace();
        }
        return null;
    }
```

2. Dekodieren eines stegaongraphierten Bildes
Das Bild liegt in Form eines URI Pfads vor. Für Komplettes Beispiel: siehe Beispiel App [StegImageActivity](https://github.com/robertd99/StegaExampleApp/blob/main/app/src/main/java/com/example/stegaexampleapp/StegImageActivity.java)

```
 decodeImageButton = (Button) findViewById(R.id.stegImageDecodeButtonId);
        decodeImageButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                try {
                    //if the Data is of type PNG
                    if(getUriMimType(rawFileUri).equals("png") || getUriMimType(encodedFileUri).equals("png")) {
                        //ImageSte() responsible for PNG Steganography
                        Steganography imageSteg = new ImageSteg();
                        byte[] decodedResult = imageSteg.decode(steganographyArray);
                        decodedTextView.setText(new String(decodedResult));
                    }
                } catch (MediaNotFoundException e) {
                    e.printStackTrace();
                } catch (UnsupportedMediaTypeException e) {
                    e.printStackTrace();
                } catch (UnknownStegFormatException e) {
                    e.printStackTrace();
                }

            }
        }); 
```

3. Ein Bild soll steganographiert und hochgeladen werden auf Reddit
Das Bild liegt in Form eines URI Pfads vor. Für Komplettes Beispiel: siehe Beispiel App [UploadFileActivity](https://github.com/robertd99/StegaExampleApp/blob/main/app/src/main/java/com/example/stegaexampleapp/UploadFileActivity.java)
```
uploadFileBtn = (Button) findViewById(R.id.uploadFileButtonId);
uploadFileBtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {


                Runnable run = new Runnable() {
                    
                            SocialMedia socialMedia = null;
                            if(selectedNetworkString.equals("reddit")) {
                                socialMedia = new Reddit(null);
                            }
                            if(selectedNetworkString.equals("imgur")){
                                socialMedia = new Imgur(null);
                            }
                            socialMedia.setToken(new Token(accesToken, 999999999));

                            byte[] steganographedBytes = null;
                            if(getUriMimType(fullFileUri).equals("png")) {
                                Steganography imageSteg = new ImageSteg();
                                try {
                                    steganographedBytes = imageSteg.encode(steganographyArray, enterMessage.getText().toString().getBytes());
                                    Log.i("steganographedBytes size", String.valueOf(steganographedBytes.length));
                                    Log.i("UploadFile bytes", String.valueOf(steganographedBytes.length));
                                    boolean succesfullUpload =  socialMedia.postToSocialNetwork(steganographedBytes, MediaType.valueOf(getUriMimType(fullFileUri).toUpperCase()), enterSearchKeyword.getText().toString());

                                    
                                } catch (MediaNotFoundException e) {
                                    e.printStackTrace();
                                } catch (UnsupportedMediaTypeException e) {
                                    e.printStackTrace();
                                }
                                catch (MediaReassemblingException e) {
                                    e.printStackTrace();
                                } catch (MediaCapacityException e) {
                                    e.printStackTrace();
                                } catch (BitmapInaccuracyException e) {
                                    e.printStackTrace();
                                }
                            }
                        }
                    }
                };
                Thread t = new Thread(run);
                t.start();
 }
        });
``` 

3.1 Um ein gültiges AccesToken für Reddit zu bekommen kann die OAuthMainActivity verwendet werden. Diese wird mit den Parametern "selectedNetwork":"reddit" und die zu "activityToCall":"UploadFileActivity" aufgerufen.
```
Intent intent = new Intent(this, OAuthMainActivity.class);
        intent.putExtra("selectedNetwork","reddit);
        intent.putExtra("activityToCall", "UploadFileActivity");
        startActivity(intent);
```
Die UploadFileActivity bekommt nun das gültige AccesToken in dem Extra "accesToken". Das Netzwerk für welches dieses Token gilt wird via das Extra "selectedNetwork" in Kleinbuchstaben übergeben.

4. Auf ein SocialMedia Reddit soll ein Keyword "test" hinzugefügt werden. Für Komplettes Beispiel: siehe Beispiel App [AddRemoveKeywordActivity](https://github.com/robertd99/StegaExampleApp/blob/main/app/src/main/java/com/example/stegaexampleapp/AddRemoveKeywordActivity.java)
```
SocialMedia socialMedia = new Reddit(new SocialMediaModel());
socialMedia.subscribeToKeyword("test");
```
5. Auf ein SocialMedia Reddit soll ein Keyword "test" hinzugefügt werden, dieses soll ebenfalls persistiert werden. Für Komplettes Beispiel: siehe Beispiel App [AddRemoveKeywordActivity](https://github.com/robertd99/StegaExampleApp/blob/main/app/src/main/java/com/example/stegaexampleapp/AddRemoveKeywordActivity.java)
```
String keyword = "test";
SocialMedia socialMedia = new Reddit(new SocialMediaModel());
socialMedia.subscribeToKeyword(keyword);
JSONPersistentManager.getInstance().addKeywordForApi(APINames.REDDIT,keyword);
```
6. Auf ein SocialMedia Reddit soll das keyword "test" entfernt werden und der JSONManager aktuellisiert werden.
Für Komplettes Beispiel: siehe Beispiel App [AddRemoveKeywordActivity](https://github.com/robertd99/StegaExampleApp/blob/main/app/src/main/java/com/example/stegaexampleapp/AddRemoveKeywordActivity.java)
```
String keyword = "test";
SocialMedia socialMedia = new Reddit(new SocialMediaModel());
socialMedia.unsubscribeKeyword(keyword);
JSONPersistentManager.getInstance().removeKeywordForAPI(APINames.REDDIT,keyword);
```

7. Startet die suche auf Reddit für alle susbcribed Keywords im JSONPersistentManager für reddit, und gibt die Ergebnisse an ```implSocialMediaResults```. Für Komplettes Beispiel: siehe Beispiel App [ManageSocialMediasActivity](https://github.com/robertd99/StegaExampleApp/blob/main/app/src/main/java/com/example/stegaexampleapp/ManageSocialMediasActivity.java)
```
//sets a SocialMediaModel, if you have keywords and lastTimChecked save you can either
//set them via the SocialMediaModel itself or via the SocialMedia Controller

SocialMediaModel redditModel = new SocialMediaModel();
redditModel.putAllSubscribedKeywordsAndLastTimeChecked(JSONPersistentManager.getInstance().getKeywordAndLastTimeCheckedMapForAPI(APINames.REDDIT));
reddit = new Reddit(redditModel);

//adds implSocialMediaResults as Listener. implSocialMediaResults will get updated on
//the decoded Messages and when a lastTimeChecked for a specific keyword has changed
reddit.addAsListener(implSocialMediaResults);
reddit.startSearch();
```
