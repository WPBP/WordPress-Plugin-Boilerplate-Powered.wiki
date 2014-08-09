This boilerplate contain some functions or classes created for this project (or finded).  

# template.php

This file contain a function `pn_get_template_part()` based on `wc_get_template_part()` of WooCommerce.  
Works as the WooCommerce functions and contain a filter `pn_get_template_part`.  
The boilerplate contain a folder `templates` used by this function.

# language.php

This file contain 4 functions for create a wrapper of WPML/Ceceppa Multilingua/Polylang of the most used functions of this plugins.  

* `get_language()` return the locale
* `register_string()` register a string for translate in the backend of the plugin 
* `deregister_string()` de-register a string
* `get_string()` return a string translated 

# fake-page.php

Create a fake page, require a slug, a title and a content.  
Used in `plugin-name.php`.

# debug.php

Simple library with logging in Debug Bar plugin.  
Used in `admin/class-plugin-name-admin.php`.

# public.js

Contain DOM-Based Routing of Roots Template.