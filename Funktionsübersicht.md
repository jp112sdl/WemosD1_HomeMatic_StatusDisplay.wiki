# Funktionsweise:
## 1. Steuerung über die WebUI
In der HomeMatic Zentrale werden virtuelle (CUxD-)Dimmer erstellt.
Die Dimmerwerte entpsrechen in 10er-Schritten den 10 konfigurierten Farbwerten des StatusDisplays.<br>
Beispiele:<br>
Der Dimmerkanal 5 wird auf 14% gestellt -> LED 5 leuchtet in der konfigurierten Farbe 1<br>
Der Dimmerkanal 12 wird auf 68% gestellt -> LED 12 leuchtet in der konfigurierten Farbe 6<br>



Somit kann man in Programmen als DANN-Bedingung die LED am StatusDisplay in einer konfigurierten Farbe setzen, in dem man den Dimmer-Kanal(=LED Nummer) auf einen %-Wert der gewünschten Farbe einstellt.

## 2. Steuerung per HTTP
Es ist möglich, Funktionen und die LEDs per [HTTP-GET/POST](Direkte_HTTP_Steuerung) zu steuern.

## 3. Steuerung per UDP
Es ist möglich, Funktionen und die LEDs per [UDP](UDP_Steuerung) zu steuern.