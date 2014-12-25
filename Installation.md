There are two ways to install the extension
# By hand
# Using the Contao Extension repository module

=== By Hand ===

# Download the latest release (Contao_i18nl10n_xxxxx_xx.zip)
# Unzip the downloaded file. A new folder Contao_i18nl10n_xxxxx_xx is created.
# Copy the folder Contao_i18nl10n_xxxxx_xx/TL_ROOT/system/modules/i18nl10n into /were/you/installed/contao/system/modules/
# In the backend click  on **Extension manager** in the left menu and then click on **Update database** in the upper right corner on the screen. A new table is added to the database "tl_page_i18nl10n". This is where we store translated page titles and descriptions. "tl_articles" and "tl_content" are altered - a new field "language" is added to them.

You will see a new item in your left menu just under "Site Structure"
{{http://bitbucket.org/k.berov/i18nl10n/wiki/img/ml_pages_left_menu.png|Multilanguage Pages left menu item}}

**Note**: do not forget to set appropriate permissions so the web server can read the folder and the files in it.



=== Using the Extension Repository ===

Just click on the "Extension catalog" menu item, find the extension and click **Install**.
Finish the wizard by updating the database.
The result should be the same as seen on the screen-shot above.

You are done with installation.

Now we are going to [[Settings|set up]] the extension so we can use it.
----
Support this project by making a [[https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=LKBSGHXHS6CLC|donation]] or sending a [[http://www.amazon.de/registry/wishlist/9K0HMLQ1327M|gift]].