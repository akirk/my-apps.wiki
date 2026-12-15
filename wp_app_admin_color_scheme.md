## Auto-generated Example

```php
add_filter(
   'wp_app_admin_color_scheme',
    function(
        $fallback,
        $user_id,
        $slug
    ) {
        // Your code here.
        return $fallback;
    },
    10,
    3
);
```

## Parameters

- `$fallback` Other variable names: `$admin_color_scheme`
- `$user_id`
- `$slug`

## Files

- [class-my-apps.php:480](https://github.com/akirk/my-apps/blob/main/class-my-apps.php#L480)
```php
apply_filters( 'wp_app_admin_color_scheme', $fallback, $user_id, $slug )
```

- [class-my-apps.php:504](https://github.com/akirk/my-apps/blob/main/class-my-apps.php#L504)
```php
apply_filters( 'wp_app_admin_color_scheme', $admin_color_scheme, $user_id, $slug )
```



[← All Hooks](Hooks)
