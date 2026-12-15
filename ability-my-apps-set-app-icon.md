# my-apps/set-app-icon


Updates the icon graphic for an existing My Apps launcher app.

## Ability

- Namespace: `my-apps`
- Name: `set-app-icon`
- Label: `Set My Apps App Icon`
- Category: `my-apps`
- Execute callback: `array($this,'ability_set_app_icon')`
- Permission callback: `array($this,'can_use_customization_abilities')`
- REST API: `true`

## Input Schema

```php
array(
    'type' => 'object',
    'required' => array(
        'slug',
    ),
    'properties' => array_merge(
        array(
            'slug' => array(
                'type' => 'string',
                'description' => __('The launcher app slug from my-apps/get-all.','my-apps'),
            ),
            'revert' => array(
                'type' => 'boolean',
                'description' => __('When true, remove the custom icon override and return to the app-provided icon.','my-apps'),
            ),
        ),
        array(
            'icon' => array(
                'type' => 'object',
                'description' => __('New icon value. Use icon type letter to force a generated letter icon.','my-apps'),
                'properties' => array(
                    'type' => array(
                        'type' => 'string',
                        'enum' => array(
                            'icon_url',
                            'dashicon',
                            'emoji',
                            'gradient',
                            'letter',
                        ),
                        'description' => __('The icon representation type.','my-apps'),
                    ),
                    'value' => array(
                        'type' => 'string',
                        'description' => __('The icon value for icon_url, dashicon, emoji, or gradient.','my-apps'),
                    ),
                ),
                'additionalProperties' => false,
            ),
            'icon_url' => array(
                'type' => 'string',
                'description' => __('An image URL to use as the app icon.','my-apps'),
            ),
            'dashicon' => array(
                'type' => 'string',
                'description' => __('A WordPress Dashicon class, such as dashicons-admin-site.','my-apps'),
            ),
            'emoji' => array(
                'type' => 'string',
                'description' => __('An emoji to use as the app icon.','my-apps'),
            ),
            'gradient' => array(
                'type' => 'string',
                'description' => __('A safe CSS color or gradient used behind the default app glyph.','my-apps'),
            ),
            'use_favicon' => array(
                'type' => 'boolean',
                'description' => __('Use the app URL origin favicon when no other icon value is supplied.','my-apps'),
            ),
        ),
    ),
    'additionalProperties' => false,
)
```

## Output Schema

```php
array(
    'type' => 'object',
    'required' => array(
        'background',
        'visible_ordered',
        'apps',
    ),
    'properties' => array(
        'background' => array(
            'type' => 'object',
            'description' => __('Current launcher background state.','my-apps'),
            'required' => array(
                'slug',
                'valid_slugs',
            ),
            'properties' => array(
                'slug' => array(
                    'type' => 'string',
                    'description' => __('The selected launcher background slug.','my-apps'),
                ),
                'custom' => array(
                    'type' => 'string',
                    'description' => __('Custom CSS background value, when the selected background is custom.','my-apps'),
                ),
                'image_url' => array(
                    'type' => 'string',
                    'description' => __('The selected custom background image URL.','my-apps'),
                ),
                'attachment_id' => array(
                    'type' => 'integer',
                    'description' => __('The selected custom background image attachment ID, when available.','my-apps'),
                ),
                'valid_slugs' => array(
                    'type' => 'array',
                    'description' => __('Preset background slugs accepted by the launcher background setter.','my-apps'),
                    'items' => array(
                        'type' => 'string',
                        'enum' => self::PRESET_BACKGROUNDS,
                    ),
                ),
            ),
            'additionalProperties' => false,
        ),
        'visible_ordered' => array(
            'type' => 'array',
            'description' => __('Visible launcher app slugs in display order.','my-apps'),
            'items' => array(
                'type' => 'string',
            ),
        ),
        'apps' => array(
            'type' => 'object',
            'description' => __('Apps available to the launcher, keyed by launcher app slug.','my-apps'),
            'additionalProperties' => array(
                'type' => 'object',
                'required' => array(
                    'name',
                    'url',
                    'source',
                    'hidden',
                    'deletable',
                ),
                'properties' => array(
                    'name' => array(
                        'type' => 'string',
                        'description' => __('The launcher app display name.','my-apps'),
                    ),
                    'url' => array(
                        'type' => 'string',
                        'description' => __('The launcher app URL.','my-apps'),
                    ),
                    'source' => array(
                        'type' => 'string',
                        'enum' => array(
                            'registered',
                            'custom',
                        ),
                        'description' => __('Whether the app comes from plugin registration or launcher customization.','my-apps'),
                    ),
                    'hidden' => array(
                        'type' => 'boolean',
                        'description' => __('Whether the app is hidden from the launcher.','my-apps'),
                    ),
                    'deletable' => array(
                        'type' => 'boolean',
                        'description' => __('Whether the app can be deleted from launcher customization.','my-apps'),
                    ),
                    'icon_customized' => array(
                        'type' => 'boolean',
                        'description' => __('Whether the icon is customized by a launcher override.','my-apps'),
                    ),
                    'icon' => array(
                        'type' => 'object',
                        'required' => array(
                            'type',
                            'value',
                        ),
                        'properties' => array(
                            'type' => array(
                                'type' => 'string',
                                'enum' => array(
                                    'icon_url',
                                    'dashicon',
                                    'emoji',
                                    'gradient',
                                    'letter',
                                ),
                                'description' => __('The app icon representation type.','my-apps'),
                            ),
                            'value' => array(
                                'type' => 'string',
                                'description' => __('The app icon value.','my-apps'),
                            ),
                            'background' => array(
                                'type' => 'string',
                                'description' => __('The generated letter icon background.','my-apps'),
                            ),
                        ),
                        'additionalProperties' => false,
                    ),
                ),
                'additionalProperties' => false,
            ),
        ),
    ),
    'additionalProperties' => false,
)
```

## Metadata

```php
array(
    'annotations' => array(
        'instructions' => __('Use this when the user asks to change the icon for an existing My Apps launcher app. First call my-apps/get-all to find the slug. Provide exactly one icon value unless reverting.','my-apps'),
        'readonly' => false,
        'destructive' => false,
        'idempotent' => false,
    ),
    'show_in_rest' => true,
)
```

## Auto-generated Example

```php
$ability = wp_get_ability( 'my-apps/set-app-icon' );

if ( $ability ) {
    $input = array(
        'slug' => 'Example',
    );
    $result = $ability->execute( $input );

    if ( is_wp_error( $result ) ) {
        // Handle the error.
    } else {
        // Use the result.
    }
}
```

## Files

- [class-my-apps.php:1049](https://github.com/akirk/my-apps/blob/main/class-my-apps.php#L1049)
```php
wp_register_ability(
			'my-apps/set-app-icon',
			array(
				'label'               => __( 'Set My Apps App Icon', 'my-apps' ),
				'description'         => __( 'Updates the icon graphic for an existing My Apps launcher app.', 'my-apps' ),
				'category'            => 'my-apps',
				'input_schema'        => array(
					'type'                 => 'object',
					'required'             => array( 'slug' ),
					'properties'           => array_merge(
						array(
							'slug'   => array(
								'type'        => 'string',
								'description' => __( 'The launcher app slug from my-apps/get-all.', 'my-apps' ),
							),
							'revert' => array(
								'type'        => 'boolean',
								'description' => __( 'When true, remove the custom icon override and return to the app-provided icon.', 'my-apps' ),
							),
						),
						self::app_icon_input_schema_properties( __( 'New icon value. Use icon type letter to force a generated letter icon.', 'my-apps' ) )
					),
					'additionalProperties' => false,
				),
				'output_schema'       => self::customization_output_schema(),
				'execute_callback'    => array( $this, 'ability_set_app_icon' ),
				'permission_callback' => array( $this, 'can_use_customization_abilities' ),
				'meta'                => array(
					'annotations'  => array(
						'instructions' => __( 'Use this when the user asks to change the icon for an existing My Apps launcher app. First call my-apps/get-all to find the slug. Provide exactly one icon value unless reverting.', 'my-apps' ),
						'readonly'     => false,
						'destructive'  => false,
						'idempotent'   => false,
					),
					'show_in_rest' => true,
				),
			)
		)
```



[← All Hooks](Hooks)
