## Steuerung der LEDs via HTTP (GET/POST)

| Aufruf<br>`http://<ip>/...` |  Befehl |
|----------|-------------|
`set?led=<LEDNum>&dim=<DIMValue>` |Setzt die LED Nummer \<LEDNum\> auf den konfigurierten Farbwert 1...10. 0 = LED aus
`set?led=<LEDNum>&hex=<HEXValue>&blink=0/1` |Setzt die LED Nummer \<LEDNum\> auf den Farbwert im Hexadezimalformat (HTML-Farbcode) http://192.168.1.99/set?led=4&hex=FF0000&blink=1 = LED 4, Farbe Rot, blinkend
`sleep` | Schaltet alle LEDs aus. Neue Farbwerte können dennoch gesetzt werden. Die LEDs werden erst wieder mit `wakeup` angezeigt
`set?brightness=<xxx>` |Helligkeit der LEDs. \<xxx\> = (dunkel) 1...255 (hell)
`wakeup` | Beenden des Sleep-Mode
`wakeup?t=<n>` | Beenden des Sleep-Mode für \<n\> Sekunden. Danach werden die LEDs wieder abgeschaltet.
`getValuesFromCCU`|Erzwingt das Laden der Werte aus der CCU
`wifiStatus`| Gibt Informationen zum WLAN / Netzwerk aus