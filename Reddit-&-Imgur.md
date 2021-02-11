# Einleitung

Diese abstrakte Klasse SocialMedia dient zum posten, suchen und decoden der gefundenen Nachrichten in sozialen Netzwerken. Gefundene Nachrichten werden SocialMediaListener, welche sich bei dem jeweiligen SocialMedia als Observer geadded haben übergeben. Gesucht werden kann mit mehreren Keywords.
<br><br>

Da alle implementierten Sozialen Netzwerke eine Abstrakte Klasse (SocialMedia) extenden und somit alle gleich funktionieren, wird die Benutzung nur anhand einer Implementierung (Reddit) vorgeführt.

# Benutzung SocialMedia
Wie Eingangs erwähnt nutzen alle Soziale Netzwerke die Abstrakte Klasse SocialMedia.<br>
Die Hauptmethoden der Klasse werden in folgenden erläutert.<br>

## Methoden

```public abstract boolean postToSocialNetwork(byte[] media, MediaType mediaType, String keyword);```<br>
Mit dieser Methoden können Bilder in eine Netzwerk gepostet werden.<br>
Als Parameter übergibt man ein Bild als byte-Array, ein MediaType (immer PNG) und ein keyword.<br>
Das Bild würd unter diesem Keyword gepostet.<br>

```public abstract List<byte[]> getRecentMediaForKeyword();```<br>
Hat man einem Keyword subscribed, kann man nach diesem in dem Netzwerk suchen.<br>
Es werden die Bilder gesucht unter heruntergeladen. Aussortiert werden alle Bilder, welche älter als der letzte gespeicherte Timestamp, <br>
bzw. älter als die zuletzt durchgeführte Suche sind. Initial gibt es ein Maximum von 100 Bildern, um nicht endlos viele Bilder herunterzuladen<br>

```public boolean unsubscribeKeyword(String keyword);```<br>
Einem Keyword subscriben.<br>

```public boolean subscribeToKeyword(String keyword);```<br>
Einem Keyword unsubscriben.<br>

```public abstract void stopSearch();```<br>
Die automatisierte Suche unterbrechen.<br>

```public abstract void startSearch();```<br>
Die automatisierte Suche starten.<br>
Per Default wird die Suche alle 5 Minuten durchgeführt.<br>

```public abstract void changeSchedulerPeriod(Integer interval);``` <br>
Den Zeitintervall der Suche einstellen. Übergeben wird ein Integer, welcher die Anzahl der Minuten angibt, bis die nächste Suche durchgeführt wird.<br>

## Nutzung 

### Suche
Zur Suche ist ein Token **nicht** notwendig.<br>
Es muss lediglich ein z.B. Reddit Objekt erstellt werden.
Anschließend müssen auf mindestens einem Keyword subscribed werden.

In Code sieht das folgendermaßen aus:

```java
SocialMedia reddit = new Reddit(new SocialMediaModel());
reddit.subscribeToKeyword("katzenbilder");
reddit.startSearch();
reddit.changeSchedulerPeriod(15);
```

Im Codeblock ist der Aufruf von ```changeSchedulerPeroid``` zu sehen. Hier wird das Intervall auf 15 Minuten erhöht. <br>
Die Methode ist auch ohne vorher ```stopSearch()``` aufzurufen, aufrufbar.

### Posten

```java
SocialMedia reddit = new Reddit(new SocialMediaModel());
reddit.setToken(new Token("theAccessTokenToTheRedditNetworkAsString", 42);
reddit.postToSocialNetwork(pngAsBytes, MediaType.PNG ,"katzenbilder");
```

Hier ist zu sehen, dass vor dem Posten ein Token notwendig ist.
Ohne diesen Token ist es nicht möglich ein Bild zu Posten. 
Den Token bekommt man mithilfe der BasicAbstractAuthStrategy.

# Benutzung BasicAbstractAuthStrategy



# Imgur Problem
Auch Imgur ist bereits implementiert.<br>
Seit kurzer Zeit, hat Imgur die Häufigkeit der Requests, welche man auf die Imgur API machen darf, weiter begrenzt hat.<br>
Das hat zur Folge, dass man beim Hochladen und publizieren eines Bildes eine 429 Error Response bekommt.<br>
Ein 429 Error ist ein TooManyRequests-Error und sagt aus, dass zu viele Requests binnen einer zu kurzen Zeit auf die API von dem jeweiligen Benutzer gemacht wurden.<br><br>
Das hochladen beim Imgur gestaltet sich folgendermaßen: ```Bild hochladen -> Publizieren``` <br>
Dadurch sind mindestens 2 Request nötig, welche sehr schnell hintereinander ausgeführt werden.<br>
Ein Timeout von 5 Sekunden hat bisher nichts gebracht. Selbst ein Timeout von 5 Sekunden ist für den Nutzer schon zu lange, weshalb dieser Fehler anders behoben werden muss. Eine Lösung liegt für dieses Problem bis dato leider noch nicht vor.<br>