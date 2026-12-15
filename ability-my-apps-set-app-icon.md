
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
array('type'=>'object','required'=>array('slug'),'properties'=>array_merge(array('slug'=>array('type'=>'string','description'=>__('The launcher app slug from my-apps/get-all.','my-apps'),),'revert'=>array('type'=>'boolean','description'=>__('When true, remove the custom icon override and return to the app-provided icon.','my-apps'),),),self::app_icon_input_schema_properties(__('New icon value. Use icon type letter to force a generated letter icon.','my-apps'))),'additionalProperties'=>false,)
```

## Output Schema

```php
self::customization_output_schema()
```

## Metadata

```php
array('annotations'=>array('instructions'=>__('Use this when the user asks to change the icon for an existing My Apps launcher app. First call my-apps/get-all to find the slug. Provide exactly one icon value unless reverting.','my-apps'),'readonly'=>false,'destructive'=>false,'idempotent'=>false,),'show_in_rest'=>true,)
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
