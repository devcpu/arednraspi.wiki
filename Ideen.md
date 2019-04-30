## Softwarestack:
* asterisk + FreePbx (Telefonanlage)
* NextCloud oder Seafile (Dateiablage + ... ?)
* Wordpress oder Wiki als Informationssystem
* DHCP-Server an eth1 -> Switch (für Laptops und Telefone)
* NTP-Server (zusammen mit RTC für Zeitsync)
* HTML-Seite mit Telemetriedaten (siehe unter Hardware)


## Hardware
* RTC (Zeitbasis) Raspberry hat keine eigene RTC, Internetuhr stehen ggf. nicht zur Verfügung, Uhrzeit ist aber für viele wichtig
* BM280 (Temperatur, Luftdruck, Luftfeuchtgkeit)
* Lichtsensor ()
* INA219 (Akkuzustand Basisanlage)
* 1-wire für DS18S20 (Innentemperatur?)
* Bewegugsmelder (Spaßprojekt könnte als Alarm benutzt werden)
* Raspberry Nano mit Kamera-Modul? (testen)
* USB-GPS-Modul für Standort und Zeit
* LCD-Display für aktuellen Status (CPU-Temp/Uhrzeit/UI-Monitor)
* PowerOff Taster für Raspberry
* USB-Schnellladebuchse
* Licht
* Anschlussmöglichkeit für Solarpanels und Lademöglichkeit durch Auto, Netzteil o.ä.

## Handling
* alle Systeme sind (de-) aktivierbar, per default alles deaktiviert außer SSH
