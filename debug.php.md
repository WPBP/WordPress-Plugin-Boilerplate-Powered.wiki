# Description
This file contain a debug system that show the output in the Debug Bar plugin.

# How Works
Check before if the user is the admin and WP_DEBUG set as true.  
In [admin/class-plugin-name-admin.php #134](https://github.com/Mte90/WordPress-Plugin-Boilerplate-Powered/blob/master/plugin-name/admin/class-plugin-name-admin.php#L134) is used:

```
require_once( plugin_dir_path( __FILE__ ) . 'includes/debug.php' );
$debug = new Pn_Debug( $this );
$debug->log( __( 'Plugin Loaded', $this->plugin_slug ) );
```