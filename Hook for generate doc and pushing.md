post-receive hook

```
#!/bin/bash
GIT_WORK_TREE=/path/wp-content/plugins/WordPress-Plugin-Boilerplate-Powered/ git checkout -f gh-pages

echo "Generating new documentation"
git checkout master -- plugin-name/ > /dev/null | /path/wp-content/plugins/WordPress-Plugin-Boilerplate-Powered/apigen.sh 
echo "Add to the repo"
git rm -r plugin-name/ > /dev/null
git add ./*.html ./*.js resources/*.css > /dev/null
git commit -m "updated documentation after last push in master"
git push origin gh-pages > /dev/null
echo "Pushed new documentation"
git checkout master
```