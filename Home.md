Welcome to the SharksystemsSteganographyAndroid wiki!

SharksystemsSteganographyAndroid ist ein Projekt zum verstecken, veröffentlichen und finden von Nachrichten in sozialen Netzwerken.
Die Bibliothek enthält Java-Klassen speziell für Android und ist nicht lauffähig auf der Java RE. Das Repository der Java Version dieses Projekts findet sich [hier](https://github.com/enricoDec/ProjektStudiumSteganography).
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




