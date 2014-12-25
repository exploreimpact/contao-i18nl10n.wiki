##  Seiten übersetzen
Bevor Übersetzungen im Frontend ausgegeben werden können ist es zwingend die entsprechenden Sprachvarianten als Mehrsprachige Seite im gleichnamigen Modul anzulegen.
Das Hinzufügen von Übersetzungen über das Backend-Modul //Mehrsprachige Seiten// zu einer Seite funktioniert gleich wie das Hinzufügen von Artikeln zu einer Seite. Die Erfassungsmaske für eine Seitenübersetzung gleicht zum grössten Teil der Erfassungsmaske für eine neue Seite.

{{img/v1/page_basic_form_en.png|Erweiterte Erfassungsmaske der Seitenstruktur}}

{{img/v1/page_en.png|Baumansicht des BE-Moduls Mehrsprachige Seiten}}

{{img/v1/page_form_en.png|Erweiterte Erfassungsmaske des BE-Moduls Mehrsprachige Seiten}}

###  Besonderheiten
* **Alias**
    ** Das i18nl10n Modul unterstützt die Verwendung von lokalisierten Alias (z.B. http://www.mysite.com/bg/студенти.html)
* **Sprache veröffentlichen**
    ** Die Sichtbarkeit kann wie bei einer "normalen" Seite über das Auge oder die entsprechende Option (//L10N veröffentlichen//) in der Erfassungsmaske festgelegt werden.
* **Seite in Standardsprache ausblenden**
    ** Es ist auch möglich die Standardsprachen Version einer Seite auszublenden. Dazu kann in der entsprechenden Seite die Option (//L10N veröffentlichen//) deaktiviert werden.
    ** **ACHTUNG:** In diesem Fall wird ein 404 Fehler beim Aufrufen der Seite in dieser Sprache ausgegeben, da es keinen Fallback gibt!

----
Weiter zu [[v1_content_de|Inhaltselemente übersetzen]]
\\
\\
Entwicklung mit einer [[https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=LKBSGHXHS6CLC|Spende]] oder einem [[http://www.amazon.de/registry/wishlist/9K0HMLQ1327M|Geschenk]] unterstützen.