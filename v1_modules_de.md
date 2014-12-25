== Nachrichten und andere Module übersetzen ==
Im Gegensatz zu den Artikeln können News (noch) nicht mehrsprachige erstellt werden. Trotzdem ist es möglich auf einer Mehrsprachigen Seite Nachrichten in den verschiedenen Sprachen direkt auf einer Seite anzubieten.

=== Internationalisierte Nachrichten ===
Um mit dem i18nl10n Nachrichten in mehreren Sprachen ausgeben zu können werden folgende Schritte benötigt:
# Ein Nachrichtenarchiv pro Sprache anlegen
# Über //Layout/Themes > Frontend-Module// ein Nachrichten-Modul pro Sprache anlegen
# Alle Module auf der gewünschten Seite und mit Angabe der entsprechenden Sprache über ein Inhaltselement //Modul// in die Seite einbinden

{{img/v1/news_en.png|Nachrichtenarchive nach Sprache getrennt als Inhaltselement des Typs Modul eingebunden}}

=== Internationalisierte Module ===
* Um ein beliebiges Modul mehrsprachig anzubieten, wird das entsprechende Modul pro Sprache angelegt und dann jeweils als Inhaltselement //Modul// auf der gewünschten Seiten unter Angabe der zugehörigen Sprache in die Seite eingebunden


=== Internationalisierte Custom Content Elements (RockSolid) ===
* Um ein Custom Content Element von Rocksolid mehrsprachig anzubieten, muss das Template lediglich um folgende Zeilen ergänzt werden:

{{{
#!php
      'language' => array(
        'label' => array('Sprache', 'Bitte eine der verfügbaren Sprachen wählen'),
        'inputType' => 'standardField',
      )
}}}

----
Zurück zur [[v1_de|Übersicht]]
\\
\\
Entwicklung mit einer [[https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=LKBSGHXHS6CLC|Spende]] oder einem [[http://www.amazon.de/registry/wishlist/9K0HMLQ1327M|Geschenk]] unterstützen.