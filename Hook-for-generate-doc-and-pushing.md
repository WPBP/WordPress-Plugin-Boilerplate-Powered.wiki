pre-push hook

```
#!/bin/bash
branch=`git rev-parse --abbrev-ref HEAD`

if [ $branch != 'gh-pages' ]; 
then

    GIT_WORK_TREE=/var/www/VVV/www/boilerplate/htdocs/wp-content/plugins/WordPress-Plugin-Boilerplate-Powered git checkout -f gh-pages

    echo "Generating new documentation"
    git rm -r ./docs > /dev/null
    git checkout master -- plugin-name/ > /dev/null | /var/www/VVV/www/boilerplate/htdocs/wp-content/plugins/WordPress-Plugin-Boilerplate-Powered/apigen.sh > /dev/null 
    echo "Add to the repo"
    git rm -r -f plugin-name/ > /dev/null
    git rm -r -f ./docs/ > /dev/null
    git add ./docs/* > /dev/null
    git commit -m "updated documentation after last push in master"
    git push origin gh-pages > /dev/null
    echo "Pushed new documentation"
    git checkout master
    git submodule update --recursive
    git submodule foreach git pull origin master
fi
exit 
```