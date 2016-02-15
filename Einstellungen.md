Nach der Installation sind die SeriesPlugin-Einstellungen  unter „Erweiterungen“ zu finden.



[[image:Picture 4|544x392px|C:\Users\Sven\AppData\Local\Microsoft\Windows\INetCache\Content.Word\Bild 1.jpg]]



Nach dem Öffnen des Einstellungsfensters bieten sich zahlreiche Optionen, die nachfolgend erläutert werden.

[[image:Bild 2 - Einstellungen 1.jpg|605x338px]]

{| class="prettytable"
|-
|
SeriesPlugin aktivieren:    

|
hiermit kann das Plugin deaktiviert werden, ohne es vom System entfernen zu müssen

|-
|
Serien-Info im Info-Menü anzeigen

|
bei Aktivierung wird das Info-Fenster bei langem Drücken der Info-Taste zur laufenden TV-Sendung angezeigt (weiter oben in der Einleitung schon beschrieben)

|-
|
Serien-Info im Erweiterungen-Menü anzeigen

|
Es wird im Erweiterungen-Menü ein zusätzlicher Menüpunkt „Serieninfo (SP)“ angezeigt

|-
|
Serien-Info im EPG-Menü anzeigen

|
In der Einfach-EPG-Ansicht wird bei Drücken der Menü-Taste das Info-Fenster zur aktuell ausgewählten Sendung aufgerufen

|-
|
Serien-Info in Kanalauswahl anzeigen

|
Bei Drücken der MenüTaste im Kanalauswahlfenster erscheint ein Menü, in dem ein zusätzlicher Menüpunkt „Serieninfo (SP)“ angezeigt wird

|-
|
Timerliste aus dem Erweiterten Menü prüfen

|
es wird im Erweiterungen-Menü ein zusätzlicher Menüpunkt „Timerliste auf Serien prüfen (SP)“ angezeigt

|-
|
Episoden-Vorlage für den Aufnahmetitel

|
Hier kann gewählt werden, wie der Aufnahmetitel gebildet wird. Die in unterschiedlicher Konstellation wählbaren Optionen werden nachfolgend erläutert:

Org = Originalwert

Series = von SP ermittelter Serien-Name

S01E01 = mind. 2-stellige Angabe von Staffel/Episode

S1E1 = mind. 1-stellige Angabe von Staffel/Episode

SRaw bzw. ERaw = Angabe des kompletten von SP ermittelten Wert für Staffel/Episode (spielt z.B. eine Rolle bei Ausstrahlung von Doppelfolgen einer Serie)

|-
| colspan="2" |
Beispiele zur Episoden-Vorlage für den Aufnahmetitel:



Org S01E01     =  „The Big Bang Theory S09E02“

Org S1E1    =  „The Big Bang Theory S9E2“

Org S01E01 Title     =  „The Big Bang Theory S09E02 Ehevollzug!“

Org S1E1 Title     =  „The Big Bang Theory S9E2 Ehevollzug!“

Org Title S01E01     =  „The Big Bang Theory Ehevollzug! S09E02“

Org Title S1E1     =  „The Big Bang Theory Ehevollzug! S9E2“

Org - S01E01 - Title     =  „The Big Bang Theory - S09E02 - Ehevollzug!“

Org - S1E1 - Title     =  „The Big Bang Theory - S9E2 - Ehevollzug!“

Series S01E01 Title     =  „The Big Bang Theory S09E02 Ehevollzug!“



Unterschied zwischen Org und Series (z.B. bei Serien, wo die Folge/Nr. schon im Titel steht):

Org S01ERaw Title     =  „Sturm der Liebe (2395) S01E2395 Folge 2395“

Series S01ERaw Title     =  „Sturm der Liebe S01E2395 Folge 2395“



Beispiel zur Verwendung von ERaw bei Austrahlung von Doppelfolgen:

Series S01E01 Title     = „Zoo S01E12 Das Heilmittel/Die letzte Hoffnung“ 

Series S01ERaw Title    = „Zoo S01E12/13 Das Heilmittel/Die letzte Hoffnung“ 



Hinweis zum nachträglichen Umbenennen mit SeriesPlugin von bereits gespeicherten Aufnahmen:



Hier gilt zu beachten, dass die Verwendung von „Org“ oder „Series“ unterschiedliche Auswirkungen auf den eigentlichen Dateinamen hat. Das betrifft jedoch nicht den angezeigten Namen in der Filmauswahl bzw. im EMC, sondern nur den im Hintergrund tatsächlich verwendeten Dateinamen im Aufnahme-Verzeichnis.



- Dateiname der Aufnahme im Aufnahme-Verzeichnis:

20160213 1200 - Pro7 HD - Futurama S07E09 Freier <nowiki>Wille.ts</nowiki>



- neuer Dateiname nach Serien-Umbenennung mit der Vorlagen-Option „Org“:

20160213 1200 - Pro7 HD - Futurama S07E09 Freier Wille S07-E09 Freier <nowiki>Wille.ts</nowiki>



- neuer Dateiname nach Serien-Umbenennung mit der Vorlagen-Option „Series“

Futurama S07-E09 Freier <nowiki>Wille.ts</nowiki>

|-
|
Episoden-Vorlage für die Aufnahmebeschreibung

|
Die gleichen Varianten wie beim Aufnahmetitel kann man auch für die Aufnahmebeschreibung auswählen

|-
|
E2: Dateinamen-Zusammensetzung der Aufnahmen

|
Hier kann ausgewählt werden, ob kurze oder lange Dateinamen verwendet werden sollen – ansonsten die Auswahl „Standard“ (= lang) verwenden

|-
| colspan="2" |
Erläuterung für die Option „E2: Dateinamen-Zusammensetzung der Aufnahmen“:



Lange Dateinamen = Datum Zeit – Sender – Episoden-Vorlage

Bsp: „20160111 2009 - ProSieben HD - The Big Bang Theory - S09E02 - Ehevollzug!.ts“



Kurze Dateinamen = Datum – Episoden-Vorlage

Bsp: „20160111 - The Big Bang Theory - S09E02 - Ehevollzug!.ts“

|-
|
Episoden-Vorlage Aufnahmeverzeichnis

|
Ähnlich wie bei der Episoden-Vorlage können auch hier Einstellungen für das verwendete Aufnahme-Verzeichnis verwendet werden

Original = verwendeter Aufnahmepfad (dabei wird auch ein im AutoTimer anderes gewähltes Verzeichnis genutzt)

|-
| colspan="2" |
Hier sind zusätzlich noch die Vorlagen für „Kanal“ und „Service“ möglich:



Original/Series/01/         =  „/media/hdd/movie/The Big Bang Theory/09/“

Original/Series/S01/        =  „/media/hdd/movie/The Big Bang Theory/S09/“

Original/Series/Raw/        =  „/media/hdd/movie/The Big Bang Theory/09/“

Original/Series/Season 01/              =  „/media/hdd/movie/The Big Bang Theory/Staffel 09/“

Original/Series 01/              =  „/media/hdd/movie/The Big Bang Theory 09/“

Original/Series S01/              =  „/media/hdd/movie/The Big Bang Theory S09/“

Original/Series Season 01/              =  „/media/hdd/movie/The Big Bang Theory Staffel 09/“

Original/Service/Series Season Raw/   

=  „/media/hdd/movie/1:0:19:EF75:3F9:1:C00000:0/The Big Bang Theory Staffel 09/“

Original/Channel/Series Season Raw/ 

=  „/media/hdd/movie/ProSieben HD/The Big Bang Theory Staffel 09/“



|-
|
Voreingestellte Staffel

|
1 

Wenn keine Staffel ermittelt werden kann, wird für das Pattern {season} der eingestellte Wert gesetzt.

|-
|
Voreingestellte Episode

|
1

Wenn keine Episode ermittelt werden kann, wird für das Pattern {episode} der eingestellte Wert gesetzt.

|-
|
Sonderzeichen im Titel ersetzen

|
Hier wird festgelegt, welche Zeichen im Titel entfernt werden sollen - Standard: :\!\\,\(\)‘?

|-
|
Hauptbouquet für Kanal-Editor

|
Legt fest, welches Bouquet im Kanal-Editor als Startbouquet verwendet wird (Erläuterungen zum Kanal-Editor siehe unten)

|-
|
Datei(en) umbenennen

|
Ja - Erlaube das umbenennen von bestehenden Aufnahmen



Nein – Bestehende Aufnahmen werden nicht umbenannt. Nur der Eintrag der Meta Datei wird angepasst

|}


[[image:Bild 3 - Einstellungen 2.jpg|605x339px]]

{| class="prettytable"
|-
|
Verwende ältere Dateinamen (ä to ae)

|
Hierbei werden Sonderzeichen bereinigt und Umlaute ersetzt: ä -&gt; ae



Nur sichtbar, wenn vorherige Option „Erlaube umbenenen“ gesetzt ist

|-
|
Wenn die Datei vorhanden ist, Dateinamen um ‘_‘ erweitern

|
Sofern eine Datei bereits vorhanden ist, die genauso heißt, wie die aktuelle Namensgebung durch SP, so wird der Dateiname um ein „_“ erweitert.



Nur sichtbar, wenn vorherige Option „Erlaube umbenenen“ gesetzt ist

|-
|
Warnungen anzeigen nach Aufnahme(n) umbenennen (Popup)

|
Zeigt ein Warnhinweis-Fenster, falls es beim Umbenennungen Fehler gab

|-
|
Erfolgreiches umbenennen von Aufnahme(n) anzeigen (Popup)

|
Zeigt ein Hinweis-Fenster nach dem erfolgreichen Umbenennen von Aufnahmen

|-
|
Anzeigedauer Umbenennen Popup

|
Legt fest, nach wie viel Sekunden das Popup-Fenster automatisch ausgeblendet wird (in Sekunden)



Nur sichtbar, wenn vorherige Option gesetzt ist

|-
|
Maximale Zeichenabweichung um Folge(n) zu erkennen

|
Standardwert liegt bei 15 Minuten

|-
|
Titel Suchtiefe

|
Wenn eine Serie nicht identifiziert werden kann, wird der Titel um ein Wort gekürzt und die Suche wiederholt.

Jede Tiefe steht dabei für ein Wort weniger

Original: "The A B C"

Tiefe 0: "A B C"

Tiefe 1: "A B"

Tiefe 2: "A"

0 bedeutet es werden nur führende Artikel aus dem Serientitel entfernt 

Es wird empfohlen, die Suchtiefe auf „0“ zu belassen und nur in Ausnahmen bis auf „2“ hochzustellen.

|-
|
Überspringe Suche wenn Vorlage übereinstimmt

|
Es wird geprüft ob der Name (Timer oder Aufnahme) der eingestellten Vorlage (Pattern) übereinstimmt.

Bsp: Serie S01E01 Title

Da SxxExx gefunden wird, wird nicht noch einmal nach Serieninformationen gesucht

|-
|
Suchen während einer Aufnahme deaktivieren

|
Erlaube das Suchen von Serieninformationen auch wenn gerade eine Aufnahme getätigt wird.



Bei Leistungsschwacher Hardware kann es ist sinnvoll dies einzuschalten

|-
|
SeriesPlugin unabhängig vom AutoTimer ausführen

|
Damit kann die Integration in den AutoTimer deaktiviert werden. Das SeriesPlugin sucht dann alle x Stunden (im Setup einstellbar) nach neuen Timern und entsprechenden Serieninformationen.

|-
|
Prüfe Timer auf entsprechenden EPG Eintrag

|
Prüft ob zu dem timer auch ein EPG Eintrag vorhanden ist.



Sinnvoll wenn Sendungen verschoben werden, um doppelte Aufnahmen zu verhindern.

|-
|
Zeige Warnungen nach Timer Erstellung (Popup)

|
Zeigt ein Warnhinweis-Fenster, falls es beim Erstellen von Timern einen Fehler gab

|-
|
Zeige fehlerfreie Timer Erstellung (Popup)

|
Zeigt ein Hinweis-Fenster nach dem erfolgreichen Erstellen von Timern

|-
|
Anzeigedauer Timer Popup

|
Legt fest, nach wie viel Sekunden das Popup-Fenster automatisch ausgeblendet wird (in Sekunden)



Nur sichtbar, wenn vorherige Option gesetzt ist

|-
|
Zeitlimit für Anfragen zum Proxy (Sekunden)

|
Gibt an, wie lange SP maximal versucht, die Serien-Informationen aus dem Internet abzurufen – nach dieser Zeit wird eine Abfrage automatisch mit einem „Time out“ beendet

|-
|
Alternative Kanalnamen Datei

|
In der angegeben Datei werden alternativ die Kanalzuordnungen gespeichert – sonst in der etc/enigma2/ <nowiki>seriesplugin_channels.xm</nowiki>l

|-
|
Episoden-Vorlage Datei

|
Angabe der zu verwendenden Vorlage-Datei für den Aufnahmetitel

|}


[[image:Bild 4 - Einstellungen 3.jpg|605x338px]]

{| class="prettytable"
|-
|
Dateiverzeichnis-Vorlage Datei

|
Angabe der zu verwendenden Vorlage-Datei für das Aufnahme-Verzeichnis

|-
|
AT: Abfrage automatisch

|
AutoTimer Option - Soll der AutoTimer nach einem Bootvorgang automatisch starten

|-
|
AT: Startverzögerung (in Minuten)

|
AutoTimer Option - Zeitliche Verzögerung der automatischen Suche des AutoTimers nach einem Bootvorgang

|-
|
AT: Abfrage-Intervall (in Stunden)

|
AutoTimer Option - Legt fest, wie oft SeriesPlugin den AutoTimer auf neue Einträge prüft

|-
|
AT: Zeitlimit (in Minuten)

|
AutoTimer Option - Legt fest wie lange der AutoTimer insgesamt suchen darf (TimeOut)

|-
|
Debug: Schreibe Debug Nachrichten (shell)

|
Gibt Debug-Informationen während der Nutzung in einer laufenden Shell-Sitzung (Telnet) aus

|-
|
Debug: Protokolldatei erstellen (Log)

|
Aktiviert die Erstellung einer Logdatei zur Fehleranalyse (in den Einstellungen kann diese Datei über die blaue Taste aufgerufen werden)



<nowiki>http://wiki.blue-panel.com/index.php/Enigma2_Ausgaben_protokollieren</nowiki>

|-
|
Debug: Protokolldatei Pfad

|
Gibt Pfad und Dateinamen der Log-Datei an (Standard: /tmp<nowiki>/seriesplugin.lo</nowiki>g)

Diese Option ist nur sichtbar, wenn die vorherige Option „Debug: Protokolldatei erstellen (Log)“ aktiviert ist

|-
|
AT: Schreibe Debug Nachrichten (Shell)

|
Gibt Debug-Informationen bei der Arbeit mit dem AutoTimer in einer laufenden Shell-Sitzung (Telnet) aus.



<nowiki>http://wiki.blue-panel.com/index.php/Enigma2_Ausgaben_protokollieren</nowiki>

|-
|
AT: Protokolldatei erstellen (Log)

|
Protokolliere die Ausgaben des Autotimers in einer Logdatei zur Fehleranalyse

Nur sichtbar, wenn vorherige Option gesetzt ist

|-
|
E2: Aktiviere Debug-Aufzeichnung (Timer-Protokoll)

|
Aktiviert die Erstellung einer Logdatei (Timer-Protokoll) von Enigma2 zur Fehleranalyse

|}


Zur erfolgreichen Nutzung des SeriesPlugins ist es erforderlich, die eigene verwendete Kanalliste im Plugin sogenannten Web-Kanälen zuzuordnen. Das ist erforderlich, damit das SeriesPlugin die genutzten Sender bei der Suche definitiv zuordnen kann.

Sollte man diesen Schritt vergessen haben, weist das Plugin im Serien-Info-Fenster mit dem Vermerk „Kanalliste prüfen“  (bzw. „check the channel name“) darauf hin.

Zur Kanalzuweisung ruft man in den SeriesPlugin-Einstellungen mit der gelben Taste den Kanaleditor auf, wo man die Sender automatisch (wieder gelbe Taste) oder manuell (mit OK) dem jeweiligen Web-Kanal zuweisen kann.



Bei Aufruf des Kanal-Editors wird man darauf hingewiesen, dass die Zuordnung jeweils bei SD und HD-Programmen erfolgen muss (wenn ZDF HD zugewiesen ist und man nimmt etwas auf SD ZDF auf, werden die Folgen nicht erkannt, wenn SD ZDF nicht auch ein Web-Kanal  zugewiesen wurde).

Links befinden sich die Sender der Dreambox und rechts die zugewiesenen Web-Kanäle.

[[image:Bild 5 - Kanaleditor.jpg|605x340px]]

   Erläuterung zu den möglichen Tasten-Befehlen im Kanal-Editor:

{| class="prettytable"
|-
|
Vor/Zurück (Bouquet-Wechsel)





|
Das Start Bouquet im Kanal-Editor wird in den Einstellungen in der Option „Hauptbouquet für Kanal-Editor“ festgelegt. Im Kanaleditor selbst kann man mit den Vor/Zurück-Bouquet-Tasten auch schnell die Bouquets wechseln. Die bestehenden Zuordnungen bleiben dabei erhalten.

|-
|
OK















|
Mit OK kann man einen Kanal zuweisen. 

Dabei sind auch mehrere Zuordnungen parallel möglich.

Das ist sinnvoll bei doppelt genutzten Kanälen. Bsp: Nick / Comedy Central 



|-
|
gelbe Taste

|
Mit der gelben Taste wird die automatische Zuweisung der Webkanäle gestartet. Es ist möglich, dass dabei nicht alle Kanäle erkannt und zugewiesen werden, so dass danach in Einzelfällen eine manuelle Web-Kanalzuweisung erforderlich ist.

|-
|
blaue Taste

|
Mit blau kann man eine Zuordnung aufheben

|-
|
rote Taste

|
Mit der roten Taste wird der Kanal-Editor beendet.

|}


