#Included

* wp-boilerplate-version.sh (check below)
* .compatinfomin.php for [PHP Compat Info](https://github.com/llaville/php-compat-info) scroll the page
* .php_cs for [PHP-CS-Fixer](https://github.com/fabpot/PHP-CS-Fixer)
* apigen.sh script for generate a docs folder with the documentation

##wp-boilerplate-version

USE:

```
wp-boilerplate-version /path/my-new-plugin/ 1.1.1
```
Change the version in README.txt, plugin-slug.php and public/class-plugin-slug.php

Download the script, move in /usr/local/bin and set the permission 
```
wget -O /usr/local/bin/wp-boilerplate-version https://raw.githubusercontent.com/Mte90/WordPress-Plugin-Boilerplate-Powered/master/wp-boilerplate-version.sh | chmod +x /usr/local/bin/wp-boilerplate-version
```

##phpcompatinfo

```
phpcompatinfo analyser:run --filter=.compatinfomin.php ./
```

Check if the plugin can work on PHP 5.2 (minimum requirement for WordPress).  
There may be a false positive for ```JSON_PRETTY_PRINT``` but in the code there is a version check for this.

##Localization Tools

The WordPress Plugin Boilerplate uses a variable to store the text domain used when internationalizing strings throughout the Boilerplate. To take advantage of this method,
there are tools that are recommended for providing correct, translatable files:

* [Poedit](http://www.poedit.net/)
* [makepot](http://i18n.svn.wordpress.org/tools/trunk/)
* [i18n](https://github.com/grappler/i18n)
* [grunt-wp-i18n](https://github.com/blazersix/grunt-wp-i18n)

Any of the above tools should provide you with the proper tooling to localize the plugin.

##External resources

On [https://github.com/sudar/wp-plugin-in-github](https://github.com/sudar/wp-plugin-in-github) there is many useful snippet for the deploy.  

    clone-from-svn-to-git.sh - Use this script to clone your WordPress Plugins from SVN into git/github
    deploy-plugin.sh - Use this script to push your WordPress Plugin updates to SVN from git/github
    readme-converter.sh - Use this script to convert readme files between Github markdown and WordPress repo markdown format
    create-archive.sh - Use this script to create a zip archive of the Plugin
    update-version.sh - Use this script to update version string in all the files of the Plugin
