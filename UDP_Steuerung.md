### UDP (Port = 6690):
| Zeichenfolge | Befehl |
|----------|-------------|
`led=<LEDNum>&hex=<HEXValue>` |Setzt die LED Nummer \<LEDNum\> auf den Farbwert im Hexadezimalformat (HTML-Farbcode)
`sleep` | Schaltet alle LEDs aus. Neue Farbwerte können dennoch gesetzt werden. Die LEDs werden erst wieder mit `wakeup` angezeigt
`wakeup` | Beenden des Sleep-Mode
`wakeup?t=<n>` | Beenden des Sleep-Mode für \<n\> Sekunden. Danach werden die LEDs wieder abgeschaltet.
`brightness=<xxx>`| Helligkeit der LEDs. \<xxx\> = (dunkel) 1...255 (hell)

Beispielaufrufe mit socat:

Gerät aufwecken:
`echo "wakeup" | socat - udp-sendto:<ip>:6690`

