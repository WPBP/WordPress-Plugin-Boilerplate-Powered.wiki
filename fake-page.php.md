# Description
Simple class that generate a fake page on the fly, based on https://coderwall.com/p/fwea7g

# How Works

Require a slug, a title and a content.
In [plugin-name.php #67](https://github.com/Mte90/WordPress-Plugin-Boilerplate-Powered/blob/master/plugin-name/plugin-name.php#L67) is used:

```
new Fake_Page(
array(
'slug' => 'fake_slug',
'post_title' => 'Fake Page Title',
'post content' => 'This is the fake page content'
)
);
```