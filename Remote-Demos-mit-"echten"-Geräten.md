# Remote-Demos mit „echten“ Geräten

Wollt ihr den aktuellen Stand eurer App im Rahmen einer Videokonferenz präsentieren, so kommt, abhängig davon, welche Art von App ihr entwickelt, die Verwendung eines Emulators nicht immer infrage, da die Demonstration auf einem physischen Gerät erfolgen muss. Beispiele für ein solches Szenario sind Anwendungsfälle, in denen bestimmte Hardware oder Sensorik eines physischen Gerätes, wie die Kamera, Bluetooth oder Beschleunigungssensor, zum Einsatz kommen. Die Demonstration soll trotzdem für alle Teilnehmer*innen gut sichtbar und nachvollziehbar sein.

## Kamera-Setup

Da Demos mit echten Geräten anstelle von Emulatoren normalerweise dann zum Einsatz kommen, wenn Interaktionsmöglichkeiten demonstriert werden sollen, welche auf Letzteren nur schwer durchgeführt werden können, ist es empfehlenswert, das Gerät mit einer Kamera abzufilmen.

Mit am unkompliziertesten sind hierfür USB-Webcams, welche dann in der entsprechenden Videokonferenz-Anwendung als Video-Quelle ausgewählt werden können. Wie genau das Kamera-Setup aussieht, hängt von der Anwendung ab. Zum Beispiel: 

- Soll ein Schrittzähler demonstriert werden, so würde man die Webcam so platzieren, sodass man im Bild einige Schritte mit dem Gerät in der Hand laufen kann.
- Für ein Kompass-Feature reicht eine Top-Down-Ansicht auf einen Tisch ausgerichtet aus.

Der Hintergrund sollte aber so neutral wie möglich sein, sodass von der Demonstration nicht unnötig abgelenkt wird.

Wie (un-)kompliziert das Setup ist, hängt außerdem von euren verfügbaren Mitteln ab; wie dieses hinter der Kamera aussieht, ist aber eher irrelevant, weswegen ein Karton oder Bücher gut ein Stativ ersetzen können.

![Kamera-Setup](https://raw.githubusercontent.com/ASE-Projekte-WS-2021/ase-ws-21-konferenzassistent/main/wiki/media/remote_demo_camera_setup.jpg)
<p align="center"><i>Rudimentäres Kamera-Setup, Top-Down-Ansicht auf Gerät</i></p>

## Das Gerät für die Demo vorbereiten

Idealerweise hat man ein dezidiertes Gerät für Demonstrationszwecke zur Verfügung, auf welchem keine persönlichen Informationen gespeichert sind und/oder Benachrichtigungen von der Demo ablenken. Um ein persönliches Gerät auf eine Demo vorzubereiten, empfehlen sich folgende Schritte:

- Platziert eure App auf einer neuen, leeren Seite eures Startbildschirms (so sind andere installierte Apps nicht einsehbar) und entfernt ggf. Apps aus eurer Schnellstartleiste.
- Wechselt Start- und ggf. Sperr-Hintergründe. Die meisten vom Hersteller mitgelieferten Hintergründe eignen sich hierfür gut, denn sie sind relativ neutral und nicht sehr aufdringlich.
- Aktiviert den „Bitte nicht stören“-Modus (Einstellungen > Benachrichtigungen > Bitte nicht stören) eures Gerätes, um Benachrichtigungen anderer Apps zu unterdrücken. Achtet ggf. darauf diesen so zu konfigurieren, dass der Modus nicht unterbrochen werden kann, ihr kein optisches oder akustisches Signal bei Benachrichtigungen erhaltet und richtet eine Ausnahme für eure App ein, sofern Benachrichtigungen teil der Demo sind, sowie für Medientöne, falls in eurer App Ton abgespielt wird.
- In den Android-Einstellungen, unter System > Entwickleroptionen (siehe [hier](https://developer.android.com/studio/command-line/adb#Enabling), falls nicht aktiviert) > Demomodus der System-UI beide Optionen aktivieren. Diese Option bewirkt, dass die Benachrichtigungsleiste mit einer generischen Version ohne Benachrichtigungen und Batteriewarnungen angezeigt wird. [Die Leiste kann auf Wunsch angepasst werden.](https://android.googlesource.com/platform/frameworks/base/+/master/packages/SystemUI/docs/demo_mode.md)

Auch falls ihr selbst kein Problem damit haben solltet, persönliche Informationen in der Demo zu zeigen, so lenken Benachrichtigungen anderer Apps usw. ab, weswegen diese Schritte in jedem Fall durchgeführt werden sollten.

![App vor neutralem Hintergrund, "Bitte nicht stören"-Einstellungen, Demomodus](https://raw.githubusercontent.com/ASE-Projekte-WS-2021/ase-ws-21-konferenzassistent/main/wiki/media/remote_demo_device_prep.jpg)
<p align="center"><i>Links nach rechts: App vor neutralem Hintergrund, "Bitte nicht stören"-Einstellungen, Demomodus in den Entwickleroptionen</i></p>
  
## Geräte-Bildschirm teilen mit scrcpy

Wenn ihr über euer Kamera-Setup das Gerät abfilmt, so ist nicht der Bildschirm nicht gut sichtbar, aufgrund von Faktoren wie die Bedienung des Gerätes (Hände im Weg) oder niedriger Auflösung der Kamera. Abhilfe schaffen hier Werkzeuge, die den Bildschirm des Android-Gerätes auf euren PC/Laptop streamen.

[scrcpy](https://github.com/Genymobile/scrcpy) (vmtl. kurz für Screen Copy) ist ein Tool, mit welchem der Bildschirm über USB (oder TCP/IP) verbundener Android-Geräte angesehen und bedient werden kann. Im Videokonferenz-Tool lässt sich dann die Kamera als Video-Quelle und der Android-Bildschirm als Bildschirmquelle übertragen. So richtet ihr das Tool ein:

- [Aktiviert adb (Android Debug Bridge) Debugging auf eurem Android-Gerät.](https://developer.android.com/studio/command-line/adb#Enabling) Nutzt ihr das Gerät schon zum Debugging, so habt ihr den Schritt wahrscheinlich bereits durchgeführt.
- Ladet scrcpy für eurer Betriebssystem herunter (weiterer Verlauf geht von Windows aus, Mac und Linux sollten analog funktionieren).
- Verbindet euer Gerät über USB und erlaubt USB-Debugging.
- Öffnet Eingabeaufforderung/PowerShell im entpackten Ordner (Umschalttaste + Rechtsklick > PowerShell-Fenster hier öffnen) und führt den Befehl ```.\scrcpy.exe``` aus. (Das Tool lässt sich zwar auch direkt ausführen, im Falle eines Fehlers terminiert das Tool jedoch direkt, weshalb sich die Fehlermeldung nicht lesen lässt.)

Hat alles geklappt, so öffnet sich nun ein Fenster, in welchem der Bildschirm des Android-Bildschirms abgebildet wird. Das Gerät kann sowohl normal, als auch per Mausklicks am PC/Laptop bedient werden.


![scrcpy starten](https://raw.githubusercontent.com/ASE-Projekte-WS-2021/ase-ws-21-konferenzassistent/main/wiki/media/remote_demo_scrcpy.gif)
<p align="center"><i>scrcpy unter Windows starten (Umschalt-Taste wird beim Rechtsklick ins Fenster gedrückt)</i></p>

Sollte das Tool nicht starten, verweist auf die Fehlermeldung. Die meisten Probleme lassen sich durch einmaliges Ausführen des Befehls ```.\adb.exe kill-server``` lösen. Stellt außerdem sicher, dass euer Gerät als einziges angeschlossen ist. Dies schließt evtl. laufende Emulatoren mit ein. (Alternativ spezifiziert ihr die *serial*, siehe [hier](https://github.com/Genymobile/scrcpy/blob/master/README.md#multi-devices).)

Wollt ihr das Gerät per TCP/IP verbinden, so schließt das Gerät per USB an und führt den Befehl ```.\scrcpy.exe --tcpip``` aus. Anschließend könnt ihr das Gerät trennen und über den Befehl ```.\scrcpy.exe --tcpip=192.168.1.1``` euch mit dem Gerät verbinden. (192.168.1.1 ist ein Platzhalter für die IP-Adresse des Android-Gerätes im gleichen Netzwerk, wie der PC/Laptop.) Beachtet jedoch, dass im Vergleich zu USB die Übertragung wesentlich fehleranfälliger ist.

Weitere Möglichkeiten, um scrcpy auf eure Bedürfnisse anzupassen, findet ihr in der [README des Tools](https://github.com/Genymobile/scrcpy/blob/master/README.md).

Alternativ zu scrcpy kann man das Android-Gerät per z.B. USB-C-zu-HDMI-Kabel und USB-Capture Card (Preise variieren, günstigste für 10–20 Euro auf Amazon) mit PC/Laptop verwenden und als Videoquelle im Videokonferenz-Tool nutzen. Um in diesem Fall außerdem den Kamera-Feed gleichzeitig mitzuübertragen, bietet es sich an, beide Video-Outputs in einer virtuellen Kamera zusammenzufassen und diese zu übertragen.

## Kombination mit OBS Studios virtueller Kamera

Open Broadcaster Software (OBS) Studio ist ein Open-Source-Tool, hauptsächlich genutzt für Videoaufnahme und Livestreaming. Neben diesen bietet das Tool zudem ein „Virtuelle Kamera“ Feature, mit welchem ihr eine in OBS Studio erstellte Szene als Video-Quelle für andere Programme, wie Videokonferenz-Tools, bereitstellt.

In diesem konkreten Fall führt man den Kamera- und Geräte-Feed zu einem Feed zusammen:

![OBS Virtuelle Kamera](https://github.com/ASE-Projekte-WS-2021/ase-ws-21-konferenzassistent/blob/main/wiki/media/remote_demo_virtual_camera.gif)
<p align="center"><i>OBS Studios "Virtuelle Kamera" in Kombination mit scrcpy, leider leichte Verzögerung zu bemerken (<a href="https://play.google.com/store/apps/details?id=net.androgames.compass">Kompass-App (öffnet Link zu Google Play Store)</a>)</i></p>

Folgt hierfür folgenden Schritten:

- [Downloadet und installiert OBS Studio.](https://obsproject.com/de/download)
- (Wählt im Autokonfigurationsassistenten aus, dass ihr nur die virtuelle Kamera verwendet. (Werkzeuge (T) > Autokonfigurationsassistent))
- Fügt Quellen zur Szene hinzu (detaillierte Erklärung [hier](https://obsproject.com/wiki/OBS-Studio-Overview#scenes-and-sources))
  - Kamera: Quellen > +-Button > Videoaufnahmegerät > [Name der Kamera]
  - scrcpy: Quellen > +-Button > Spielaufnahme > Modus: Bestimmtes Fenster erfassen > Fenster: [Name des Gerätes]
    - Spielaufnahme läuft oft flüssiger als Fensteraufnahme. Wenn Spielaufnahmen nicht funktioniert: Fensteraufnahme > Fenster: [Name des Gerätes]
  - Capture Card: Analog zu Kamera.
- Passt die Position der Quellen in der Szene an (vergrößern/-kleinern, repositionieren)
- Startet die virtuelle Kamera mit dem entsprechenden Button. (Virtuelle Kamera starten)

Im Videokonferenz-Tool kann nun als Video-Quelle „OBS Virtual Camera“ ausgewählt werden. Dieses „Gerät“ überträgt den Inhalt der erstellten Szene.