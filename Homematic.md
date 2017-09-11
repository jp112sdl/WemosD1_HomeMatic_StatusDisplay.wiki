### Erstellen eines neuen CUxD Exec (sofern nicht bereits vorhanden!)<br>
<img src="https://github.com/jp112sdl/WemosD1_HomeMatic_StatusDisplay/blob/master/Images/CUxD_Exec_erstellen.png">

### Erstellen eines neuen CUxD Dimmers<br>
<img src="https://github.com/jp112sdl/WemosD1_HomeMatic_StatusDisplay/blob/master/Images/CUxD_Dimmer_erstellen.png"><br>
**Das Bild ist nur exemplarisch. Es sind alle Dimmerkanäle (1 - 16) im WENN-Block als Bedingung hinzuzufügen**

### Erstellen eines Programms<br>
<img src="https://github.com/jp112sdl/WemosD1_HomeMatic_StatusDisplay/blob/master/Images/HomeMatic_Programm.png">

Das Skript im DANN-Block (die IP-Adresse ist entsprechend anzupassen!):
```
string displayIP = "192.168.1.99";
string channel = dom.GetObject(((dom.GetObject("$src$")).Channel())).Name();
real r = dom.GetObject("$src$").Value();
r = r + 0.0000001;

integer val = ( r * 10).ToInteger();
integer ledNum = channel.StrValueByIndex(":", 1).ToInteger();

dom.GetObject("CUxD.CUX2801001:1.CMD_EXEC").State ("/usr/local/addons/cuxd/curl -s -k -d led="#ledNum#" -d dim="#val#" http://"#displayIP#"/set");