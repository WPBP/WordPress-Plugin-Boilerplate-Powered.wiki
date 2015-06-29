This is the complete boilerplate organization that the generator clean for a custom use.  
The index.php are not included in the list.
NB: Note that if you include your own classes, or third-party libraries, there are three locations in which said files may go:

1. `plugin-name/includes` is where shared functionality should be placed between `public` and `admin`
2. `plugin-name/admin/includes` is where dashboard-specific classes and dependencies should be placed
3. `plugin-name/public/includes` is where public-specific classes and dependencies should be placed

* admin (contain the file loaded in the backend)
  * assets
    * css
      * admin.css (include the code for the Plugin Settings tabs and At Glance Dashboard Widget)
    * js
      * admin.js (include the Settings tabs code)
    * sass
      * admin.sass (include the code for the Plugin Settings tabs and At Glance Dashboard Widget)
  * includes
    * [CMB2](https://github.com/WebDevStudios/CMB2)
    * [CMB2-ShortCode](https://github.com/WebDevStudios/CMB2-Shortcode)
    * [WP Contextual Help](https://github.com/voceconnect/wp-contextual-help)
    * [Wp Admin Notice](https://github.com/nathanielks/wordpress-admin-notice)
    * [PointerPlus](https://github.com/Mte90/pointerplus)
    * [CPT_Columns](https://github.com/Mte90/WordPress-Plugin-Boilerplate-Powered/blob/master/plugin-name-admin-includes-CPT_Columns.php)
    * [debug.php](https://github.com/Mte90/WordPress-Plugin-Boilerplate-Powered/wiki/debug.php)
  * views
    * admin.php (the plugin settings page view with the fields, import/export of settings)
  * class-plugin-name-admin.php
* assets
  * banners and screenshot used by Wordpress Plugin Repo
* help-docs
  * demo-example.html (loaded in the help section in the cpt demo editing)
  * pn_settings.html (loaded in the help section on the settings plugin page)
* includes
  * [CPT_Core](https://github.com/jtsternberg/CPT_Core)
  * [Taxonomy_Core](https://github.com/jtsternberg/Taxonomy_Core)
  * [Widgets-Helper](https://github.com/jabga/WordPress-Widgets-Helper-Class)
  * [fake-page.php](https://github.com/Mte90/WordPress-Plugin-Boilerplate-Powered/wiki/fake-page.php)
  * [language.php](https://github.com/Mte90/WordPress-Plugin-Boilerplate-Powered/wiki/language.php)
  * [template.php](https://github.com/Mte90/WordPress-Plugin-Boilerplate-Powered/wiki/template.php)
  * widgets - folder with example for use the Widgets-Helper class
* languages
* public
  * assets
    * css
      * public.css (loaded in the frontend)
    * js
      * public.js (include DOM-based Routing library)
    * sass
      * public.sass (loaded in the frontend)
  * includes
    * [requirements.php](https://github.com/Mte90/WordPress-Plugin-Boilerplate-Powered/wiki/requirements.php)
  * views
    * public.php
  * class-plugn-name.php
* templates
  * content-demo.php
* plugin-name.php
* uninstall.php

###Assets

The assets directory provides two files that are used to represent plugin header images.

When committing your work to the WordPress Plugin Repository, these files should reside in their own `assets` directory, not in the root of the plugin. The initial repository will contain three directories:

1. `branches`
2. `tags`
3. `trunk`

You'll need to add an `assets` directory into the root of the repository. So the final directory structure should include *four* directories:

1. `assets`
2. `branches`
3. `tags`
4. `trunk`

Next, copy the contents of the `assets` directory that are bundled with the Boilerplate into the root of the repository. This is how the WordPress Plugin Repository will retrieve the plugin header image.

Of course, you'll want to customize the header images from the place holders that are provided with the Boilerplate.