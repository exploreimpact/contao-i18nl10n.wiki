== Intro ==
Standardmässig verwendet Contao 3 für mehrsprachige Websites mehrere Seitenstrukturen. Jede Seitenstruktur ist genau für 1 Sprache verantwortlich. Besteht eine Domain aber gleich aus mehreren Dutzend Seiten und mehreren Sprachen, kann es sehr aufwendig werden die Inhalte, Module und Seiten über alle Sprachen synchron zu halten.

Mit dem i18nl10n Modul lässt sich der Inhalt einer mehrsprachigen Website einfacher verwalten.

=== Das Modul setzt voraus ===
# Es gibt nur eine einzige Root-Seite (bzw. 1 Domain/Seitenbaum)
# Die Standardsprache ist dieser Root-Seite zugewiesen
# Für jede übersetzte Seite muss es immer auch eine Seite in der Grundsprache geben
# Die Funktion "Sprache zur URL hinzufügen" in den Contao "Frontend-Einstellungen" ist nicht aktiviert (Modul-Alternative verwenden)


=== Das Modul bietet ===
# Mehrsprachige Inhalte mit nur einem Seitenbaum
# Eindeutige URLs in jeder Sprache
# Pro Seite in der Grundsprache kann eine Übersetzung für den Titel, den Seiten-Titel, die Beschreibung und anderen Werten in jeder der definierten Sprachen angelegt werden
# Automatische Erzeugung von lokalisierten Seiten beim Anlegen einer neuen Seite im Seitenbaum
# Lokalisierung von allen bestehenden Seiten über das "Mehrsprachige Seiten" Modul
# Die im Frontend verfügbaren Sprachen hängen nicht von den im Backend verwendeten Sprachen ab
# Jedes Inhaltselement innerhalb eines Artikels kann einer eigenen Sprache zugeordnet werden oder als sprachunabhängig definiert werden
# Ein Frontend Modul für den Sprachwechsel
# Zwei Frontend Templates für lokalisierte oder für lokalisierte und internationalisierte Menüs
# Automatische Sprachwahl beim Seitenaufruf
# Breadcrumbs werden automatisch der gewählten Sprache angepasst
# Texte des Contao-Cores werden im Frontend automatisch übersetzt


=== Das Modul ist nicht geeignet wenn ===
# Wenn Seitenstrukturen für mehrere Domains oder pro Sprache angelegt werden sollen. Hier ist das Contao eigene System im Vorteil


=== Verwendung ===
Um die Mehrsprachigkeit mit i18nl10n auf deiner Seite zu Verwalten musst du das Modul zuerst [[v1_install_de|installieren]] und anschliessend [[v1_settings_de|konfigurieren]]. Um die Übersetzungen fortlaufend zu prüfen macht es anschliessend zuerst einmal ein [[language_selection_de|Sprachwahl-Modul]] für das Frontend anzulegen und ein geeignetes Template für das [[v1_navigation_de|Navigationsmenü]] zu wählen. Anschliessend kannst du Übersetzungen für deine [[v1_page_de|Seiten]], [[v1_content_de|Inhalte]] und [[v1_news_de|Nachrichten]] anlegen.


----
Weiter zur [[v1_install_de|Installation]]
\\
\\
Entwicklung mit einer [[https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=LKBSGHXHS6CLC|Spende]] oder einem [[http://www.amazon.de/registry/wishlist/9K0HMLQ1327M|Geschenk]] unterstützen.