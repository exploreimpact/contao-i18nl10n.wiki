##  Konfiguration
Bevor wir die nötigen Einstellungen für das i18nl10n Modul vornehmen, solltest du dir über folgende Punkte im klaren sein:
* Was wird die Fallbacksprache deiner Seite sein?
* Welche Sprachen müssen neben der Fallbacksprache zur Auswahl stehen?
* Wie sollen die Seitenpfade aussehen?
    * http://www.mysite.com/de/inhalt.html
    * http://www.mysite.com/inhalt.de.html
    * http://www.mysite.com/inhalt.html?language=de
    * http://www.mysite.com/index.php/de/inhalt.html
    * http://www.mysite.com/index.php?id=8&language=de

* Vor der Konfiguration solltest du über deine Root-Seite prüfen, ob die gewünschte Fallback-Sprache eingestellt ist
    * **WARNUNG:** Aktuell kann es noch zu Problemen kommen, wenn die Sprache der Rootseite nachträglich geändert wird, da Contao die restlichen Seiten nicht mit der neuen anpasst!
* Öffne anschliessend die "Einstellungen" unter "System" in der linken Backend-Modul-Leiste
* Navigiere zum Abschnitt (Mehrsprachige Inhalte (i18nl10n)"
* Über "Seitensprachen" kannst du festlegen, welche Sprachen für deine Website verfügbar sind
    * Beachte, dass hier auch die Fallbacksprache angegeben werden muss!
    * Die Reihenfolge der Sprachen legt auch die Reihenfolge in der Sprachwahl des Frontends fest
    * Es können jeder Zeit neue Sprachen hinzugefügt oder nicht mehr benötigte entfernt werden
* Die Option "Standardsprache" gibt nochmals die Fallback-Sprache der Root-Seite wieder
* Abschliessend *kann* noch **eine** der Optionen "Alias mit Sprachkürzel erweitern" oder "Die Sprache zur URL hinzufügen" gewählt werden

![Erweiterte Formularmaske der Contao-Einstellungen](img/v1/settings_de.png)


###  Möglichkeiten der Konfiguration

####  Frontend-Einstellungen
**URLs umschreiben**
<pre><code>
JA: http://www.mysite.com/...
NEIN: http://www.mysite.com/index.php/...
</pre></code>

**Die Sprache zur URL hinzufügen**
Nicht unterstützt!

**Auto_item aktivieren**
<pre><code>
JA: http://www.mysite.com/index.php/news/artikel.html
NEIN: http://www.mysite.com/index.php/news/item/artikel.html
</pre></code>

**Keine Seitenaliase verwenden**
<pre><code>
JA: http://www.mysite.com/index.php?id=2
NEIN: http://www.mysite.com/index.php/alias.html
</pre></code>

####  Mehrsprachige Inhalte (i18nl10n)
**Alias mit Sprachkürzel erweitern**
<pre><code>
JA: http://www.mysite.com/index.php/inhalt.de.html
NEIN: http://www.mysite.com/index.php/inhalt.html?language=de
</pre></code>

**Die Sprache zur URL hinzufügen**
<pre><code>
JA: http://www.mysite.com/index.php/de/inhalt.html
NEIN: http://www.mysite.com/index.php/inhalt.html?language=de
</pre></code>



Weiter zu den [Frontend-Modulen](v1_fe_module_de)

***
Entwicklung mit einer [Spende](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=LKBSGHXHS6CLC) oder einem [Geschenk](http://www.amazon.de/registry/wishlist/9K0HMLQ1327M) unterstützen.