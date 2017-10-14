### Anlernen der 16 Taster am Wemos

**Da die Toleranzen der Widerstände recht groß sind, müssen die Taster mit der sich aus der Verdrahtungsmatrix zusammensetzenden Widerstandsfolge "verheiratet" werden**

Dazu hält man den Konfigurations-Taster (an D1) lange gedrückt.<br>
Alle LEDs erlöschen und es leuchtet nur die 1. LED rot.<br>
Nun drückt man den zu LED 1 zugehörigen Taster. Die LED wird grün.<br>
Es leuchtet die 2. LED rot. Es ist nun der 2. Taster zu drücken.<br>
... <br>
Diese Prozedur ist für alle 16 Taster nachfolgend durchzuführen.<br>
Nach Abschluss dieser Routine wird der ursprüngliche LED Zustand wiederhergestellt.<br>
_Beispiel: Tasterleiste neben dem Display_<br>
_Der 4. Taster wartet darauf, gedrückt zu werden_<br>
<img src="https://github.com/jp112sdl/WemosD1_HomeMatic_StatusDisplay/blob/master/Images/taster_config.jpg" width="300"><br>


_Beispiel: Montierte Tasterleisten am Display_<br>
<img src="https://github.com/jp112sdl/WemosD1_HomeMatic_StatusDisplay/blob/master/Images/taster_montiert.jpg"><br>