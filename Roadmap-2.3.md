The plan is to update more the code and be more modern but as always similar to the WordPress code.

* Remove `get_instance` from classes
* `_construct` need to be used only for hooks
* Admin view code to initialize to move in a dedicated class
  * Load tab by a method
* Split stuff in Admin extra in different classes
* Create `uninstall.php` file
* Split features in specific files (looking for cases)
* Create a loader for file to use also for settings based
* Create a folder for code about integration with other plugins
* Improve prefix on filenames
* Include class by composer and not referencing manually
* Create uninstall file
* Create a library for this https://github.com/DevinVinson/WordPress-Plugin-Boilerplate/blob/master/plugin-name/includes/class-plugin-name-loader.php with hooks and https://github.com/DevinVinson/WordPress-Plugin-Boilerplate/pull/337/files
* Create a method `register_hooks` like for https://github.com/Yoast/wordpress-seo/blob/98a7f3a26b2bca6e6a8159d9c0d912d7a2fe40f1/inc/interface-wpseo-wordpress-integration.php (the purpose of this method is only to register hooks)