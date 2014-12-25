##  Frontend-Module einrichten
Zur Prüfung und späteren Anzeige der mehrsprachigen Inhalte, ist es sinnvoll als nächstes das Template für die Navigation anzupassen und ein Modul für das Umschalten der Seitensprache anzulegen. Beide Schritte setzen voraus, das
* Ein Theme angelegt wurde
* Ein Layout angelegt wurde

###  Navigation
Das i18nl10n Modul kennt drei "Arten" von Navigationen
* Standard-Navigation
    ** In allen Sprachen wird die gleiche Navigation ausgegeben. Keine Lokalisierung, keine Internationalisierung des Menüs.
* Lokalisierte Navigation
    ** In allen Sprachen werden die gleichen Navigationspunkte in der entsprechenden Übersetzung angezeigt.
* Lokalisierte & internationalisierte Navigation
    ** Jede Sprache zeigt nur die verfügbaren Navigationspunkte in der entsprechenden Übersetzung.

Für jede der oben genannten Optionen stellt i18nl10n ein Template zur Verfügung. Dieses im Backend von Contao über //Layout/Themes > Frontend-Module// im entsprechenden Frontend-Modul mit der Option "Navigationstemplate" festgelegt werden. Wurde noch kein Frontend-Modul vom Typ "Navigationsmenü" angelegt, kannst du das vor der Auswahl des Templates noch tun.
Folgende Templates stehen zur Auswahl:
* nav_default (Standard)
    ** Keine Lokalisierung, keine Internationalisierung
* nav_l10n
    ** Lokalisierung, keine Internationalisierung
* nav_i18nl10n
    ** Lokalisierung, Internationalisierung

{{img/v1/module_nav_en.png|Ein sprachabhängiges Navigationstemplate zuweisen}}

###  Sprachwahl
Ebenfalls in den Frontend-Modulen des gewünschten Themes (//Layout/Themes > Frontend-Module//) **kann** jetzt noch eine Sprachwahl für das Frontend als Modul erzeugt werden:
1. Über die Funktion //Neues Modul// ein neues Frontend-Modul vom Typ //Sprachwahl// aus der Kategorie //i18nl10n//
1. Lege bei //Template// fest wie die Sprachwahl gerendert werden soll:
    ** lang_default: Als Listenelement(<ul>)
    ** lang_select: Als DropDown (<select>)
1. Falls du dich für //lang_default// entschieden hast, kannst du dich noch entscheiden, ob und welchen mitgelieferten Style du auf das Modul anwenden möchtest:
    ** Flagge & Beschriftung
    ** Nur Beschriftung
    ** Nur Flagge
    ** Keinen Style anwenden

{{img/v1/module_lang_en.png|Eine Sprachwahl einrichten}}

###  Modul einbinden
Sobald eines oder beide der oben genannten Module erstellt wurden können sie pro Layout (//Layout/Themes > Layout > [Layout-Name]//) an der gewünschten Position mit der Option //Frontend-Module > Eingebundene Modul// ausgegeben werden. Natürlich können diese Module auf Wunsch auch als Inhaltselement in einem Artikel verwendet werden.

###  Besonderheiten
* Für die korrekte Ausgabe von Breadcrumbs müssen keine Einstellungen vorgenommen werden.

----
Weiter zur [[v1_page_de|Seiten übersetzen]]
\\
\\
Entwicklung mit einer [[https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=LKBSGHXHS6CLC|Spende]] oder einem [[http://www.amazon.de/registry/wishlist/9K0HMLQ1327M|Geschenk]] unterstützen.