The S214 Settings library includes support for the Software Licensing extension for Easy Digital Downloads. It's really included for my internal use, but anyone who wants to use it is certainly free to. Using the licensing field is pretty simple. Simply add it as you would any other field, and include the following code somewhere in your plugin:

```
if( ! class_exists( 'S214_License' ) ) {
    require_once __DIR__ . '/includes/libraries/S214-Settings/modules/licensing/class.s214-license.php';
}
new S214_License( __FILE__, 'your-plugin', 'Your Plugin', 'plugin-version', 'Your Name', 'api-url' );
```

Instantiating the `S214_License` class _looks_ like it's complicated, but it's really not. The class requires six parameters:

|Parameter|Description|
|-----|-----------|
|Plugin File|This is the _main_ file for your plugin. Remember, the main file may not always be `__FILE__`!|
|Plugin Slug|This is the slug of the plugin used in the EDD instance.|
|Plugin Name|This is the name of the plugin used in the EDD instance.|
|Plugin Version|This is the _current version_ of the plugin.|
|Author Name|Self explanitory...|
|API URL|This is the URL of the EDD Software Licensing API endpoint.|