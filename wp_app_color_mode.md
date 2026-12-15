## Auto-generated Example

```php
add_filter(
   'wp_app_color_mode',
    function(
        string $auto,
        $user_id,
        $scheme
    ) {
        // Your code here.
        return $auto;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$auto`
- `$user_id`
- `$scheme`

## Files

- [class-my-apps.php:418](https://github.com/akirk/my-apps/blob/main/class-my-apps.php#L418)
```php
apply_filters( 'wp_app_color_mode', 'auto', $user_id, $scheme )
```



[← All Hooks](Hooks)
