##  Introdoction
On default you need multiple pagetrees to create a multilingual website in Contao 3, where each tree handles exactly 1 language. If you have many pages and languages it can become a lot of work to handle your content and to keep them in sync.

The i18nl10n extension lets you handle your content in an easier way.

###  The extensions assumes that
1. There is only one singe root page (no multiple domains/pagetrees)
1. The default language is defined on this root page
1. For each translated page there is a page in the default language
1. The option "Add language to URL" in the Contao "Front end configuration" is disabled (Use extension alternative)

###  This extension supports
1. Create content for multiple languages in one pagetree
1. Unique alias for each language
1. A translation for title, page title, description and other values can be created for each defined language
1. Localized pages are created automatically when a new page is added to the pagetree
1. With just one click localizations in the defined languages can be created for an existing pagetree
1. The front end languages do not depend on the languages defined for the module
1. Each content element for articles can be attached to a certain or all languages
1. A front end module for language selection
1. Two front end templates o localize or localize and internationalize menus
1. Automatic language selection when opening website
1. Breadcrumbs are given in the selected language
1. Labels for Contao core elements are translated automatically in front end

###  This exstension is not suitable
1. If multiple domains or pagetrees for each languages are needed. In this case use the default Contao system.


###  Using the extension
To manage your multilingual website with i18nl10n you need to [[v1_install_de|install]] and [[v1_settings_de|setup]] the extension first. Next, it makes sense to create a [[language_selection_de|language switch]] and choose the desired [[v1_navigation_de|navigation]] template for your front end to check your translations while creating them. The you need to create localizations for your [[v1_page_de|pages]], [[v1_content_de|contents]] and, if needed, [[v1_news_de|news]].

----
Continue with the [[v1_install_de|installation]]
\\
\\
Support this project by making a [[https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=LKBSGHXHS6CLC|donation]] or sending a [[http://www.amazon.de/registry/wishlist/9K0HMLQ1327M|gift]].