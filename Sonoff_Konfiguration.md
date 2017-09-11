### Konfiguration des Wemos
Um den Konfigurationsmodus zu starten, muss der Wemos mit gedrückt gehaltenem Taster (gestartet werden. Die blaue LED blinkt kurz und leuchtet dann dauerhaft.

Der Konfigurationsmodus ist nun aktiv.

Auf dem Handy oder Notebook sucht man nun nach neuen WLAN Netzen in der Umgebung.

Es erscheint ein neues WLAN mit dem Namen "WemosD1-xx:xx:xx:xx:xx:xx"

Nachdem man sich mit diesem verbunden hat, öffnet sich automatisch das Konfigurationsportal.

Geschieht dies nicht nach ein paar Sekunden, ist im Browser die Seite http://192.168.4.1 aufzurufen.

Es erscheint:<br>
<img src="https://github.com/jp112sdl/WemosD1_HomeMatic_StatusDisplay/blob/master/Images/config_start.png" width="450">


"Konfigurieren" wählen. Es erscheint:<br>
<img src="https://github.com/jp112sdl/WemosD1_HomeMatic_StatusDisplay/blob/master/Images/config_leer.png" width="300"><img src="https://github.com/jp112sdl/WemosD1_HomeMatic_StatusDisplay/blob/master/Images/config_beispiel.png" width="300">

_(evtl. lade ich mal 2 gleichgroße Bilder hoch) ;)_

**Erklärung der Angaben:**
- SSID / WLAN-Key = Zugangsdaten zum heimischen WLAN
  - wenn eine statische IP festgelegt werden soll, kann man diese am unteren Ende der Konfigurationsseite eingeben
- IP der CCU2: IP der CCU2 :) 
- Gerätename: Name des CUxD Dimmers. Im Beispiel oben: "StatusDisplay"
- Boot: Lade Werte von CCU: wenn aktiviert, werden beim Hochfahren des Statusdisplays die letzten LED-Zustände von der CCU abgerufen
- Anzahl LEDs: Im "Normalfall" **16** - wer weniger oder mehr LEDs benutzen möchte, kann dies hier festlegen
- RGB Reihenfolge: Wenn die gewünschte Farbe nicht der tatsächlichen, von der LED wiedergegebenen Farbe entspricht, ist der Wert zu ändern. Die meisten WS2812B LEDs verwenden jedoch "GRB". 
- Farbe für Dimmer ...: hier legt man fest, welcher CUxD Dimmerwert (in 10er Schritten) mit welcher LED Farbe angezeigt werden soll. Die Farben sind in HEX-Werten ohne führende "#" anzugeben. Um die Farben zu "finden" gibt es online [Farbpaletten](http://htmlcolorcodes.com)