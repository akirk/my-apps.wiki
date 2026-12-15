
Register your app here.

The key is the plugin slug.
The value is an array with the following keys:
- name: The name of the app.
- icon_url: The URL to the icon.
- url: The URL to the app.

## Example

```php
add_filter( 'my_apps_plugins', function( $apps ) {
  $apps['plugin-slug'] = array(
      'name' => 'Plugin Name',
      'icon_url' => 'https://example.com/icon.png',
      'url' => 'https://example.com/plugin-url',
  );
  return $apps;
} );
```

## Parameters

- *`array`* `$apps` The apps.

## Returns

`array` The modified apps.

## Files

- [class-my-apps.php:6737](https://github.com/akirk/my-apps/blob/main/class-my-apps.php#L6737)
```php
apply_filters( 'my_apps_plugins', array() )
```

- [class-my-apps.php:6878](https://github.com/akirk/my-apps/blob/main/class-my-apps.php#L6878)
```php
apply_filters( 'my_apps_plugins', array() )
```



[← All Hooks](Hooks)
