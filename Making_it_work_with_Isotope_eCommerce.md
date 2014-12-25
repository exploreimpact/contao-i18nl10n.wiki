Version 0.3.0 is tested with *Isotope 1.3.0*, *isotope_multilingual* and *Contao 2.11.2*.
I just made a [pull request](https://github.com/isotope/core/pull/2)
to merge my patch to make it work with Isotope 1.3.1.

The patch allows Isotope to detect the site languages from the i18nl10n configuration and as result you can edit your products in the available languages.

In case they did not applied this patch yet (1.3.x) it is still possible to "convince" Isotope that the site is multilingual.
Just create a *root page* for each language and **DO NOT** publish them.
The hack works because Isotope detects site languages by making a simple
<pre><code>
#!SQL
SELECT DISTINCT language FROM tl_page
</pre></code>

The official support for *i18nl10n* in Isotope is planned for version 
[1.4.beta1](https://github.com/isotope/core/commit/ce538f23aedd60e2782c90a63af0ce5098220894).

In the front-end product languages are selected depending on the current page language.

***
Support this project by making a [donation](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=LKBSGHXHS6CLC) or sending a [gift](http://www.amazon.de/registry/wishlist/9K0HMLQ1327M).