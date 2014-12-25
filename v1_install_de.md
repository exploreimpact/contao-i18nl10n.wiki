##  Installation

Es gibt zwei Möglichkeiten das i18nl10n Modul zu installieren
* Über den Contao Erweiterungskatalog
* Manuell


###  Erweiterungskatalog
1. Im Backend das Modul "Erweiterungskatalog" öffnen
1. Nach "i18nl10n" suchen
1. Den entsprechenden Eintrag öffnen und über "Installieren" der Contao-Installation hinzufügen
1. Anschliessend solltest du aufgefordert werden die Datenbank zu aktualisieren
    ## Sollte dies nicht geschehen unbedingt "Erweiterungsverwaltung > Datenbank aktualisieren" ausführen!
1. Wurde das Modul installiert, wurde dem Menü der Backend Module der Punkt "Mehrsprachige Seiten" hinzugefügt


###  Manuell
1. Lade das für deine Contao Installation neuste Intallations-Paket als ZIP-Datei herunter
    ## Contao Erweiterungsliste: [https://www.contao.org/de/extension-list/view/i18nl10n.html](https://www.contao.org/de/extension-list/view/i18nl10n.html)
    ## Modul Repository: [https://www.github.com/verstaerker/i18nl10n](https://www.github.org/verstaerker/i18nl10n/downloads) > Tags
1. Entpacke die ZIP Datei und kopiere den Unterordner i18nl10n in das Verzeichnis /path/to/installation/system/modules
    ## Contao Erweiterungliste-ZIP: ZIP_FOLDER/TL_ROOT/system/modules/i18nl10n
    ## Modul Repository: ZIP_FOLDER/src/system/modules/i18nl10n
1. Vor dem nächsten Schritt unbedingt prüfen, ob Contao Schreibrecht auf den neu kopierten Ordner besitzt!
1. Im Contao über die Erweiterungsverwaltung die Funktion "Datenbank aktualisieren" ausführen um die nötigen Tabellen anzulegen und ein Initialisierungsscript zu durchlaufen


Weiter zur [Konfiguration](v1_settings_de)


Entwicklung mit einer [Spende](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=LKBSGHXHS6CLC) oder einem [Geschenk](http://www.amazon.de/registry/wishlist/9K0HMLQ1327M) unterstützen.