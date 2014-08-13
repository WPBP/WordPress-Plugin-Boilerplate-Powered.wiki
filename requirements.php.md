# Description

![](http://i.imgur.com/FumhsVw.png)

# How Works

In [public/class-plugin-name.php #335](https://github.com/Mte90/WordPress-Plugin-Boilerplate-Powered/blob/master/plugin-name/public/class-plugin-name.php#L335) is used:

```
new Plugin_Requirements( self::$plugin_name, self::$plugin_slug, array(
'WP' => new WordPress_Requirement( '3.9.0' ),
) );
```

Complete example from the library:

```
new Plugin_Requirements( self::$plugin_name, self::$plugin_slug, array(
	   'PHP' => new PHP_Requirement( '5.9.0' ),
	  	'WP' => new WordPress_Requirement( '3.9.0' ),
	   'Extension' => new PHP_Extension_Requirement( array('mysql', 'mysqli', 'session', 'pcre','json', 'gd', 'mbstring', 'zlib' ),
	   'Plugin' => new Plugin_Requirement( array( 
	      array( 'Plugin not installed', 'slug/slug.php' ) , 
	      array( 'Plugin not installed 2', 'slug/slug2.php' ) 
	    ) )
	  	) );
```