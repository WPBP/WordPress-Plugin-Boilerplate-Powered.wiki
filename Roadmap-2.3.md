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