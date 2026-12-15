
Register widgets by unique ID. Callbacks return data for the current user.

## Auto-generated Example

```php
add_filter(
   'my_apps_widgets',
    function( array $widgets ) {
        // Your code here.
        return $widgets;
    }
);
```

## Parameters

- *`array`* `$widgets` Definitions with app, name, layout and callback.

## Files

- [class-launcher-widgets.php:33](https://github.com/akirk/my-apps/blob/main/class-launcher-widgets.php#L33)
```php
apply_filters( 'my_apps_widgets', array() )
```



[← All Hooks](Hooks)
