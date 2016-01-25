# Description
This file contain a function `pn_get_template_part()` based on `wc_get_template_part()` of WooCommerce and `pn_get_email_template()` based on the same function. 

# How works pn_get_template_part()
Works as the WooCommerce functions and contain a filter `pn_get_template_part`.  
The boilerplate contain a folder templates used by this function.  
In [public/class-plugin-name.php #416](https://github.com/Mte90/WordPress-Plugin-Boilerplate-Powered/blob/master/plugin-name/public/class-plugin-name.php#L416) this function is used for load the template in the view of `demo`.

# How works pn_get_email_template()
This function have the same purpose of the other one but this support the multilanguage files in language folder in the template folder.

# Generator
The generator change the prefix pn_ with the initial letters of the plugin.