# Einleitung

Da alle implementierten Sozialen Netzwerke eine Abstrakte Klasse (SocialMedia) extenden und somit alle gleich funktionieren, wird die Benutzung nur anhand einer Implementierung (Reddit) vorgeführt.

# Benutzung



# Imgur Problem
Auch Imgur ist bereits implementiert.<br>
Seit kurzer Zeit, hat Imgur die Häufigkeit der Requests, welche man auf die Imgur API machen darf, weiter begrenzt hat.<br>
Das hat zur Folge, dass man beim Hochladen und publizieren eines Bildes eine 429 Error Response bekommt.<br>
Ein 429 Error ist ein TooManyRequests-Error und sagt aus, dass zu viele Requests binnen einer zu kurzen Zeit auf die API von dem jeweiligen Benutzer gemacht wurden.<br><br>
Das hochladen beim Imgur gestaltet sich folgendermaßen: ```Bild hochladen -> Publizieren``` <br>
Dadurch sind mindestens 2 Request nötig, welche sehr schnell hintereinander ausgeführt werden.<br>
Ein Timeout von 5 Sekunden hat bisher nichts gebracht. Selbst ein Timeout von 5 Sekunden ist für den Nutzer schon zu lange, weshalb dieser Fehler anders behoben werden muss. Eine Lösung liegt für dieses Problem bis dato leider noch nicht vor.<br>