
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
} );
```

## Parameters

- *`array`* `$apps` The apps.

## Returns

`array` The modified apps.

## Files

- [/my-apps.php:118](https://github.com/akirk/my-apps/blob/main//my-apps.php#L118)
```php
apply_filters( 'my_apps_plugins', array() )
```



[Hooks](Hooks)
