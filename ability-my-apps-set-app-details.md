## Ability

- Namespace: `my-apps`
- Name: `set-app-details`

## Files

- [class-my-apps.php:1005](https://github.com/akirk/my-apps/blob/main/class-my-apps.php#L1005)
```php
wp_register_ability(
			'my-apps/set-app-details',
			array(
				'label'               => __( 'Set My Apps App Details', 'my-apps' ),
				'description'         => __( 'Renames an app or changes its link in the My Apps launcher.', 'my-apps' ),
				'category'            => 'my-apps',
				'input_schema'        => array(
					'type'                 => 'object',
					'required'             => array( 'slug' ),
					'properties'           => array(
						'slug'   => array(
							'type'        => 'string',
							'description' => __( 'The launcher app slug from my-apps/get-all.', 'my-apps' ),
						),
						'name'   => array(
							'type'        => 'string',
							'description' => __( 'The app label shown in the launcher.', 'my-apps' ),
						),
						'url'    => array(
							'type'        => 'string',
							'description' => __( 'The URL opened by the app icon.', 'my-apps' ),
						),
						'revert' => array(
							'type'        => 'boolean',
							'description' => __( 'When true, remove the custom name and URL override.', 'my-apps' ),
						),
					),
					'additionalProperties' => false,
				),
				'output_schema'       => self::customization_output_schema(),
				'execute_callback'    => array( $this, 'ability_set_app_details' ),
				'permission_callback' => array( $this, 'can_use_customization_abilities' ),
				'meta'                => array(
					'annotations'  => array(
						'instructions' => __( 'Use this when the user asks to rename an app, change an app shortcut link, or revert a custom app name/link. First call my-apps/get-all to find the slug. Provide name and/or url, or set revert to true.', 'my-apps' ),
						'readonly'     => false,
						'destructive'  =>
// ...
```



[← All Hooks](Hooks)
