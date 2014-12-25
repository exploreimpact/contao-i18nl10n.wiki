You add new translations for a page the same way as you would add articles.
You should be familiar with the multilingual page form since it is just 
like the page form but with less fields.
In this form you specify the title,PageTitle,description and other elements which are 
specific to the language in which you translate the given page.
The tree might look like the following: 
![Screenshot](img/v0-4/mlpages.png)

Now you can [translate your content elements](Translating_Content_elements) in which you will put your localized content elements.
Then you can [translate your content elements](Translating_Content_elements).

##  Localized aliases

In version 0.4 were added some noticeable features.

Aliases can be localised. You can have different aliases for every language.
The aliases can be written using different alphabets. In other words unicode aliases are supported.
For example:

* http://example.com/en/students.html
* http://example.com/de/schüler.html
* http://example.com/bg/студенти.html

![Screenshot](img/v0-4/i18nl10n_aliases.png)

This feature was sponsored by [icoaching](http://www.icoaching.ch/).
I would like to thank them for this gift to the community!

##  Page localizations visibility

You can easily toggle page localizations visibility right from the "Multilanguage Pages" (L10N) tree view.

![Screenshot](img/v0-4/toggle_visibility.png)

##  Hide default language page

You can also hide the default language version for a page.
This is handy when you want to show some pages in certain languages only.
If a page has the "Hide default language" checkbox checked and a user hits
the default language version an error 404 (not found) will be shown.
Note that the page must still be "published" otherwise page translations will
not be shown too.

![Screenshot](img/v0-4/i18nl10n_hide.png)

To hide (unpublish) a page localizations(L10N) for a specific language uncheck its corresponding "Publish page" checkbox.

***
Support this project by making a [donation](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=LKBSGHXHS6CLC) or sending a [gift](http://www.amazon.de/registry/wishlist/9K0HMLQ1327M).