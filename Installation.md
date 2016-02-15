## Allgemein
Das PlugIn kann über den Feed (Erweiterungen verwalten) installiert werden oder manuell über ein ipkg. 

Die aktuellen Informationen zum Plugin sind im Support Threads des

[http://www.i-have-a-dreambox.com/ http://www.i-have-a-dreambox.com]-Forums zu finden:

[http://www.i-have-a-dreambox.com/wbb2/thread.php?threadid=168016 http://www.i-have-a-dreambox.com/wbb2/thread.php?threadid=168016]

Unter folgender Adresse gibt es eine Anleitung, wie man ein IPKG manuell installiert:&nbsp;

[http://www.dream-multimedia-tv.de/download/HowTo-Plugins-installieren.pdf http://www.dream-multimedia-tv.de/download/HowTo-Plugins-installieren.pdf]

## Abhängigkeiten des Plugins – folgende Pakete sind erforderlich:
* python-difflib
* python-json
* python-html
* python-ctypes
* python-urllib
* python-xmlrpc

Bei Nutzung des Gemini Plugins findet man das Extensions-Plugin in der Addons-Liste nur, wenn man in den Gemini-Einstellungen die Option „extra Plugins benutzen“ aktiviert hat.

[[image:Bild 7 - Gemini Einstellungen.jpg|605x356px]]



[[image:Bild 6 - Install Extensions-Liste.jpg|605x412px]]



## Manuelle Installation des Plugins:

Das SeriesPlugin ist kompatible zu OE2.0 und OE2.2. Es gibt keine unterschiedlichen Pakete!



Die Sourcen dazu als Zip von Github laden:

[https://github.com/betonme/e2openplugin-SeriesPlugin https://github.com/betonme/e2openplugin-SeriesPlugin]



Den '''Inhalt''' des SRC-Ordners per FTP in das folgende Verzeichnis der Dreambox kopieren:

/usr/lib/enigma2/python/Plugins/Extensions/SeriesPlugin

Den '''Inhalt''' des etc-Ordners (Umbenennungsvorlagen-Dateien) per FTP in das folgende Verzeichnis der Dreambox kopieren:

/etc/enigma2/

Die Sprachdatei Datei „<nowiki>po.mo</nowiki>“ po-Ordner in „<nowiki>SeriesPlugin.mo</nowiki>“ umbenennen und 

dann per FTP in folgenden Ordner der Dreambox übertragen:

/usr/lib/enigma2/python/Plugins/Extensions/SeriesPlugin/locale/de/LC_MESSAGES/



## Manuelle Installation der Sprachdatei:'''

'''

Folgende Datei über den auf der Internet-Seite vorhandenen Button Raw herunterladen

[https://github.com/betonme/e2openplugin-SeriesPlugin/blob/master/po/de.mo https://github.com/betonme/e2openplugin-...master/po/de.mo]



Die Datei anschließend in <nowiki>SeriesPlugin.mo</nowiki> umbenennen und 

dann per FTP in folgenden Ordner der Dreambox übertragen:

/usr/lib/enigma2/python/Plugins/Extensions/SeriesPlugin/locale/de/LC_MESSAGES/

## Change-Log:

Siehe GitHub: [https://github.com/betonme/e2openplugin-SeriesPlugin/commits/master https://github.com/betonme/e2openplugin-.../commits/master]

