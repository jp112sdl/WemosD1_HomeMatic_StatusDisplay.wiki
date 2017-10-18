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
<img src="https://github.com/jp112sdl/WemosD1_HomeMatic_StatusDisplay/blob/master/Images/config_beispiel.png" width="600">

**Erklärung der Angaben:**
- `SSID / WLAN-Key` = Zugangsdaten zum heimischen WLAN
  - wenn eine statische IP festgelegt werden soll, kann man diese am unteren Ende der Konfigurationsseite eingeben
- `IP der CCU2`: IP der CCU2 :) 
- `Gerätename`: Name des CUxD Dimmers. Im Beispiel oben: "StatusDisplay"
- `Boot: Lade Werte von CCU`: wenn aktiviert, werden beim Hochfahren des Statusdisplays die letzten LED-Zustände von der CCU abgerufen
- `BWM an CCU senden`: Zusätzlich zum Aufwecken des Displays kann die Bewegungserkennung auch an die CCU gesendet werden.<br>In der CCU muss dafür eine Systemvariable vom Typ "Logikwert" angelegt werden.<br>Der Name dieser Systemvariable setzt sich zusammen auf `Gerätename` und dem Zusatz `BWM`.<br>analog Beispiel oben: StatusDisplayBWM
- `Anzahl LEDs`: Im "Normalfall" **16** - wer weniger oder mehr LEDs benutzen möchte, kann dies hier festlegen
- `RGB Reihenfolge`: Wenn die gewünschte Farbe nicht der tatsächlichen, von der LED wiedergegebenen Farbe entspricht, ist der Wert zu ändern.<br>**Die meisten WS2812B LEDs verwenden jedoch "GRB".** 
- `Farbe für Dimmer...`: hier legt man fest, welcher CUxD Dimmerwert (in 10er Schritten) mit welcher LED Farbe angezeigt werden soll. Die Farben sind in HEX-Werten ohne führende "#" anzugeben. Um die Farben zu "finden" gibt es online [Farbpaletten](http://htmlcolorcodes.com)<br>Es kann auch der Farbwähler-Button geklickt werden. Es öffnet sich ein Farbwähler.
- `Blinken für Dimmerwerte ab...`: Man kann aus den 10 definierten Farben einen Anteil verwenden, der die LED blinken lässt.<br>
Beispiel:<br>
  - Wenn man 10 feste Farben möchte, dann trägt man eine 11 ein. Alle 10 Farben werden statisch leuchtend angezeigt.<br>
  - Wenn man alle 10 Farben blinken lassen möchte, ist dort eine 1 einzutragen. Egal welchen Wert man nun am CUxD Dimmer einstellt - die LED wird immer in der jeweiligen Farbe blinken.<br>
  - Wenn man bspw. die ersten 7 Farben fest und die letzten 3 Farben blinkend anzeigen lassen will, muss man eine 8 eintragen.<br>
    - Steht der CUxD-Dimmer auf 32% wird die 3. Farbe statisch angezeigt.<br>
    - Steht der CUxD-Dimmer auf 84% wird die 8. Farbe blinkend angezeigt.<br>
