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