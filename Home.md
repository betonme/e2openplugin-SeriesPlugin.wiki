**SeriesPlugin** ein PlugIn von @betonme
<hr>
<u>Inhaltsverzeichnis</u><br>
&nbsp; [1. Einleitung]()<br>
&nbsp; [ 2. Installation](https://github.com/betonme/e2openplugin-SeriesPlugin/wiki/2.-Installation)<br>
&nbsp; [ 3. Einstellungen](https://github.com/betonme/e2openplugin-SeriesPlugin/wiki/3.-Einstellungen)<br>
&nbsp; [ 4. Benutzung](https://github.com/betonme/e2openplugin-SeriesPlugin/wiki/4.-Benutzung)<br>
&nbsp; [ 5. AutoTimer](https://github.com/betonme/e2openplugin-SeriesPlugin/wiki/5.-AutoTimer)<br>
&nbsp; [ 6. XMLTV](https://github.com/betonme/e2openplugin-SeriesPlugin/wiki/6.-XMLTV)<br>
&nbsp; [ Alternative Dienste] (https://github.com/betonme/e2openplugin-SeriesPlugin/wiki/Alternative-Dienste)<br>
&nbsp; [ FAQ](https://github.com/betonme/e2openplugin-SeriesPlugin/wiki/FAQ)<br>
&nbsp; [ Tipps](https://github.com/betonme/e2openplugin-SeriesPlugin/wiki/Tipps)
<hr>

<u><b>1. Einleitung</b></u>

SeriesPlugin ist ein Plugin zum automatischen Erkennen der Serieninformationen zu:

* einer laufenden Sendung im TV-Modus
* zu einer gespeicherten Aufnahme
* zu einem geplanten Aufnahme-Timer

Dabei ergänzt SeriesPlugin die vorliegenden EPG-Daten mittels Abfrage einer Datenbank im Internet unter Nutzung der Daten von http://www.wunschliste.de und http://www.fernsehserien.de mit folgenden Informationen:

* Staffel-Nummer (Season)
* Folgen-Nummer  (Episode) 
* Titel der Folge

Diese Informationen können dann u.a. genutzt werden, um aktivierte AutoTimer, bereits bestehende Timerlisten oder bereits erstellte Aufnahmen automatisch mit diesen Angaben zu vervollständigen.

Beispiel eines normalen Aufnahme-Titels für eine aufgezeichnete Fernsehserie:     

&nbsp; _'The Big Bang Theory'_

Mit Hilfe des SeriesPlugins wird daraus dann folgender Aufnahme-Titel:

&nbsp; _'The Big Bang Theory - S09E01 - Ehevollzug!'_

Somit ist es möglich, in eine unsortierte Aufnahmeliste sehr schnell Ordnung zu bringen.


[[https://github.com/betonme/e2openplugin-SeriesPlugin/raw/master/wiki/image001.jpg|559x441px|InfoScreen]]

Bei einer laufenden Sendung im TV-Modus werden diese zusätzlichen  Informationen mit einem langen Druck auf die „Info“-Taste angezeigt (diese Option muss in den SeriesPlugin-Einstellungen aktiviert sein). Die vorhandenen Angaben aus dem EPG werden dabei um die Information zu Staffel, Folge und Folgentitel ergänzt  - siehe rot umrandeter Bereich in nachfolgender Grafik des Info-Fensters.

[[https://github.com/betonme/e2openplugin-SeriesPlugin/raw/master/wiki/image002.jpg|575x230px|Liste Aufnahmen]]