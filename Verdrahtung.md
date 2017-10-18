# Grundaufbau:<br>
(Die Datei mit dem Fritzing-Verdrahtungsplan kann [hier](https://github.com/jp112sdl/WemosD1_HomeMatic_StatusDisplay/raw/master/Images/Verdrahtungsplan.fzz) heruntergeladen werden.
)<br>
![wiring](https://github.com/jp112sdl/WemosD1_HomeMatic_StatusDisplay/blob/master/Images/wiring.png)

**Bewegungsmelder:**<br>
Beim Anschluss des Bewegungsmelders (BWM) ist anschließend erstmal nichts softwareseitig zu konfigurieren (weder am Wemos noch in HomeMatic).<br>
Es wird intern der Pegel am GPIO Pin D5 ausgewertet. Somit ist auch die Haltezeit (Einschaltzeit) am Poti des BWM einzustellen.
Zusätzlich _kann_ jedoch auch der Bewegungsmelder in die CCU integriert werden (siehe Abschnitt [BWM an CCU senden](Display_Konfiguration))

**Variante mit 16 Tastern:**<br>
(Die Datei mit dem Fritzing-Verdrahtungsplan kann [hier](https://github.com/jp112sdl/WemosD1_HomeMatic_StatusDisplay/raw/master/Images/16keys.fzz) heruntergeladen werden.
)<br>
_Es können zusätzlich 16 Taster gemäß Verdrahtungsplan an dem analogen Eingang A0 des Wemos D1 mini angeschlossen werden_
![wiring](https://github.com/jp112sdl/WemosD1_HomeMatic_StatusDisplay/blob/master/Images/wiring_taster.png)