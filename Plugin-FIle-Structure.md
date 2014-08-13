This is the complete boilerplate organization that the generator clean for a custom use.  
The index.php are not included in the list.

* admin (contain the file loaded in the backend)
  * assets
    * css
      * admin.css (include the code for the Plugin Settings tabs and At Glance Dashboard Widget)
    * js
      * admin.js (include the Settings tabs code)
  * includes
    * [CMB](https://github.com/humanmade/Custom-Meta-Boxes)
    * [CMBF](https://github.com/WebDevStudios/Custom-Metaboxes-and-Fields-for-WordPress)
    * [Select2](https://github.com/mustardBees/cmb-field-select2)
    * [WP Contextual Help](https://github.com/voceconnect/wp-contextual-help)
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
  * [Widget-Boilerplate](https://github.com/Mte90/WordPress-Widget-Boilerplate)
  * [fake-page.php](https://github.com/Mte90/WordPress-Plugin-Boilerplate-Powered/wiki/fake-page.php)
  * [language.php](https://github.com/Mte90/WordPress-Plugin-Boilerplate-Powered/wiki/language.php)
  * [template.php](https://github.com/Mte90/WordPress-Plugin-Boilerplate-Powered/wiki/template.php)
* languages
* public
  * assets
    * css
      * public.css (loaded in the frontend)
    * js
      * public.js (include DOM-based Routing library)
  * includes
    * [requirements.php](https://github.com/Mte90/WordPress-Plugin-Boilerplate-Powered/wiki/requirements.php)
  * views
    * public.php
  * class-plugn-name.php
* templates
  * content-demo.php
* plugin-name.php
* uninstall.php