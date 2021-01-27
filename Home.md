Welcome to the SharksystemsSteganographyAndroid wiki!

SharksystemsSteganographyAndroid is a Project for publishing and receiving steganographed messages via Social Medias.
This Library contains Java-Classes made for Android and will not run on "conventional" Java RE. For the standard Java Version check out: LINK
<br>
<br>
The Library contains:
 * Interface Steganography used to hide messages inside data such as PNG Files. 
 * SocialMedia Abstract Class used to publish, search and decode found messages 
 * OAuth2 implementation for Reddit and Imgur required to post data
 * Implementation for persisting Keywords and the last time they were searched for for the SocialMedia



## APIs


### SocialMedia
Diese Klasse (nebst Unterklassen) dient zur steganographischen Verschlüsselung von Nachrichten in Bildern. Nachrichten werden bei der Enkodierung als Bytearray überreicht und bei der Dekodierung als solches zurückgegeben, ihr Inhalt spielt keine Rolle.

### Unterstützte Implementationen
Unterstützt wird ausschließlich das Format PNG mit einer Bittiefe von 24 oder 32 (siehe Erklärungen LINK).

Verwendeter Algorithmus
Der zur verschlüsselung verwendete Algorithmus wurde im Rahmen des zugehörigen Projekts [LINK](link zu PC-Repository) entwickelt, seine Funktionsweise wird hier (RandomLSB) erklärt.

Verwendung des Seeds

### Generall 
SocialMedia Abstract Class:

The SocialMedia Abstract Class has 4  main usages:
1. postToSocialNetwork: used to post Data under a specific keyword (keyword can affect title of the post or other meta data depending on the SocialMedia)
2. startSearch/stopSearch: starts/stops the Search for the initalised SocialMedia with the susbcribed Keywords
3. subscribeToKeyword/unsuscbribeKeyword: adds/removes keywords that are used for the search
4. addAsListener/removeAsListener: adds/removes SocialMediaListeners to the Listeners that the results of startSearch will be published to

To post data to a SocialMedia we need to first aquire authorization from a user to post to a SocialMedia Account. This is done via the OAuth2 Protocoll. The User has to Login to their Social Media via a WebView. This WebView returns a AccesToken in form of a String which can be used to authorize a post. 
To set the AccesToken you need to call setToken(Token token) on the SocialMedia Object. The T

The keywords are stored with a long lastTimeChecked in a HashMap which tracks the last time the SocialMedia searched for entrys for that keyword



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