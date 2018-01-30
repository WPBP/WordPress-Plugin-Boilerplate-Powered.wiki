The boilerplate use composer but on default will install also the resources for development that are not required for a public release.

The best way is to execute composer only to download specific resources.  
Actually the best automated way to generate a zip is to use: https://github.com/CodeAtCode/freemius-suite/blob/master/package.sh

This script will copy the folder, cleanup for specific files and later execute composer (`composer update --no-dev`) and will generate a zip.