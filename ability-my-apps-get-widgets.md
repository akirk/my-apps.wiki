# my-apps/get-widgets

## Ability

- Namespace: `my-apps`
- Name: `get-widgets`

## Auto-generated Example

```php
$ability = wp_get_ability( 'my-apps/get-widgets' );

if ( $ability ) {
    $result = $ability->execute();

    if ( is_wp_error( $result ) ) {
        // Handle the error.
    } else {
        // Use the result.
    }
}
```

## Files

- [class-launcher-widgets.php:423](https://github.com/akirk/my-apps/blob/main/class-launcher-widgets.php#L423)
```php
wp_register_ability(
			'my-apps/get-widgets',
			$common + array(
				'label'            => __( 'List My Apps widgets', 'my-apps' ),
				'description'      => __( 'List available launcher widgets, their IDs, enabled state, one-based positions (zero for disabled), custom colors and app backgrounds. Widget contents are excluded.', 'my-apps' ),
				'execute_callback' => array( self::class, 'preferences' ),
			)
		)
```



[← All Hooks](Hooks)
