Contao uses one page-tree per language to manage multi-language sites.
 When you have a larger site (50-100 pages per language) with many languages (5-6) in the same domain it 
becomes harder and harder to manage all this, especially when you use 
many modules. Also you end with too many duplicated layouts etc.

This extension makes you work less.
###  This extension assumes the following:

1. You have only one published root page (one page-tree/domain);
1. Your default language is defined in the root page;
1. You will have corresponding translations of pages in possibly (but not mandatory) each of the other languages;
1. You will have one page in the default language, but you may not have a corresponding translation in each of the available languages;
1. You can **not** have a page-translation in one of the available languages and missing fallback page in the default language;
1. In case you need to have pages in some of the available languages, but not in the default languages better make a separate page-tree per language and do not use this extension.
1. Setting "Front end configuration"/ "Disable page alias usage" is unchecked;
1. Setting "Front end configuration"/"Add the language to the URL" is unchecked. This extension handles urls like /en/pagename.html it self.
###  Features:
1. Multilanguage site in only one page-tree;
1. Unique urls per language (i.e. home.en.html,home.de.html or /en/home.html,/de/home.html etc.);
1. Automatic localization on page creation in all available languages;
1. Localizations for all pages in the default language to all site languages with one click;
1. Pages' languages do not depend on installed backend language or admin-user language;
1. Pages under the same root can have title, pageTitle, description and other properties in many languages;
1. Content elements can have different languages in the same article or be language agnostic (Any language);
1. Frontend module for switching between page and content languages(Languages menu).
1. Switching language is possible even for users with language property already set.
1. Main navigation and breadcrumb navigation automatically show translated pages' titles.
1. Works with [[Making_it_work_with_Isotope_eCommerce.wiki|Isotope eCommerce]].
1. Multilanguage News.

To make your site multi-lingual, you first need to [[Installation|install]] //i18nl10n// and then [[Settings|configure]] it. After that you will have to localize your [[Adding languages to a page|pages]] and [[Translating Content elements|content]]. To allow users to switch the language of 
the pages, you will need to create and configure the [[Adding Languages menu in the frontend|"Languages menu"]] frontend module.
----
Support this project by making a [[https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=LKBSGHXHS6CLC|donation]] or sending a [[http://www.amazon.de/registry/wishlist/9K0HMLQ1327M|gift]].