## Ability

- Namespace: `my-apps`
- Name: `get-widgets`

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
