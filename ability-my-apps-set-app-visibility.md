
Shows or hides an app in the My Apps launcher.

## Ability

- Namespace: `my-apps`
- Name: `set-app-visibility`
- Label: `Set My Apps App Visibility`
- Category: `my-apps`
- Execute callback: `array($this,'ability_set_app_visibility')`
- Permission callback: `array($this,'can_use_customization_abilities')`
- REST API: `true`

## Input Schema

```php
array('type'=>'object','required'=>array('slug','hidden'),'properties'=>array('slug'=>array('type'=>'string','description'=>__('The launcher app slug from my-apps/get-all.','my-apps'),),'hidden'=>array('type'=>'boolean','description'=>__('Whether the app should be hidden from the launcher.','my-apps'),),),'additionalProperties'=>false,)
```

## Output Schema

```php
self::customization_output_schema()
```

## Metadata

```php
array('annotations'=>array('instructions'=>__('Use this when the user asks to hide, show, restore, or unhide one app in the My Apps launcher. First call my-apps/get-all to find the slug. Set hidden to true to hide the app, or false to restore it. For multiple visibility or order changes, prefer my-apps/set-visible-ordered.','my-apps'),'readonly'=>false,'destructive'=>false,'idempotent'=>true,),'show_in_rest'=>true,)
```

## Files

- [class-my-apps.php:1088](https://github.com/akirk/my-apps/blob/main/class-my-apps.php#L1088)
```php
wp_register_ability(
			'my-apps/set-app-visibility',
			array(
				'label'               => __( 'Set My Apps App Visibility', 'my-apps' ),
				'description'         => __( 'Shows or hides an app in the My Apps launcher.', 'my-apps' ),
				'category'            => 'my-apps',
				'input_schema'        => array(
					'type'                 => 'object',
					'required'             => array( 'slug', 'hidden' ),
					'properties'           => array(
						'slug'   => array(
							'type'        => 'string',
							'description' => __( 'The launcher app slug from my-apps/get-all.', 'my-apps' ),
						),
						'hidden' => array(
							'type'        => 'boolean',
							'description' => __( 'Whether the app should be hidden from the launcher.', 'my-apps' ),
						),
					),
					'additionalProperties' => false,
				),
				'output_schema'       => self::customization_output_schema(),
				'execute_callback'    => array( $this, 'ability_set_app_visibility' ),
				'permission_callback' => array( $this, 'can_use_customization_abilities' ),
				'meta'                => array(
					'annotations'  => array(
						'instructions' => __( 'Use this when the user asks to hide, show, restore, or unhide one app in the My Apps launcher. First call my-apps/get-all to find the slug. Set hidden to true to hide the app, or false to restore it. For multiple visibility or order changes, prefer my-apps/set-visible-ordered.', 'my-apps' ),
						'readonly'     => false,
						'destructive'  => false,
						'idempotent'   => true,
					),
					'show_in_rest' => true,
				),
			)
		)
```



[← All Hooks](Hooks)
