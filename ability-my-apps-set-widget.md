# my-apps/set-widget

## Ability

- Namespace: `my-apps`
- Name: `set-widget`

## Auto-generated Example

```php
$ability = wp_get_ability( 'my-apps/set-widget' );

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

- [class-launcher-widgets.php:432](https://github.com/akirk/my-apps/blob/main/class-launcher-widgets.php#L432)
```php
wp_register_ability(
			'my-apps/set-widget',
			$common + array(
				'label'            => __( 'Customize a My Apps widget', 'my-apps' ),
				'description'      => __( 'Show, hide, move or recolor one launcher widget by ID from my-apps/get-widgets. Position starts at 1. Use #RRGGBB for color or an empty string to restore the app background. Omitted settings are preserved.', 'my-apps' ),
				'input_schema'     => array(
					'type'                 => 'object',
					'required'             => array( 'id' ),
					'additionalProperties' => false,
					'properties'           => array(
						'id'        => array( 'type' => 'string' ),
						'enabled'   => array( 'type' => 'boolean' ),
						'show_icon' => array( 'type' => 'boolean' ),
						'settings'  => array(
							'type'                 => 'object',
							'description'          => __( 'Widget field names and option keys from get-widgets.', 'my-apps' ),
							'additionalProperties' => array( 'type' => 'string' ),
						),
						'position'  => array(
							'type'    => 'integer',
							'minimum' => 1,
						),
						'color'     => array(
							'type'    => 'string',
							'pattern' => '^(#[a-fA-F0-9]{6})?$',
						),
					),
				),
				'execute_callback' => array( self::class, 'set_widget' ),
			)
		)
```



[← All Hooks](Hooks)
