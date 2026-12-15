
Adds a custom app icon to the My Apps launcher.

## Ability

- Namespace: `my-apps`
- Name: `add-app`
- Label: `Add My Apps Icon`
- Category: `my-apps`
- Execute callback: `array($this,'ability_add_app')`
- Permission callback: `array($this,'can_use_customization_abilities')`
- REST API: `true`

## Input Schema

```php
array('type'=>'object','required'=>array('name','url'),'properties'=>array_merge(array('name'=>array('type'=>'string','description'=>__('The app icon label shown in the launcher.','my-apps'),),'url'=>array('type'=>'string','description'=>__('The URL opened by the app icon.','my-apps'),),),self::app_icon_input_schema_properties(__('Optional icon. Omit all icon fields to use a generated letter icon.','my-apps'))),'additionalProperties'=>false,)
```

## Output Schema

```php
self::customization_output_schema()
```

## Metadata

```php
array('annotations'=>array('instructions'=>__('Use this when the user asks to add or pin an app icon to the My Apps launcher. Provide a name and URL. Provide at most one icon value: icon_url, dashicon, emoji, gradient, icon { type, value }, or use_favicon.','my-apps'),'readonly'=>false,'destructive'=>false,'idempotent'=>false,),'show_in_rest'=>true,)
```

## Files

- [class-my-apps.php:966](https://github.com/akirk/my-apps/blob/main/class-my-apps.php#L966)
```php
wp_register_ability(
			'my-apps/add-app',
			array(
				'label'               => __( 'Add My Apps Icon', 'my-apps' ),
				'description'         => __( 'Adds a custom app icon to the My Apps launcher.', 'my-apps' ),
				'category'            => 'my-apps',
				'input_schema'        => array(
					'type'                 => 'object',
					'required'             => array( 'name', 'url' ),
					'properties'           => array_merge(
						array(
							'name' => array(
								'type'        => 'string',
								'description' => __( 'The app icon label shown in the launcher.', 'my-apps' ),
							),
							'url'  => array(
								'type'        => 'string',
								'description' => __( 'The URL opened by the app icon.', 'my-apps' ),
							),
						),
						self::app_icon_input_schema_properties( __( 'Optional icon. Omit all icon fields to use a generated letter icon.', 'my-apps' ) )
					),
					'additionalProperties' => false,
				),
				'output_schema'       => self::customization_output_schema(),
				'execute_callback'    => array( $this, 'ability_add_app' ),
				'permission_callback' => array( $this, 'can_use_customization_abilities' ),
				'meta'                => array(
					'annotations'  => array(
						'instructions' => __( 'Use this when the user asks to add or pin an app icon to the My Apps launcher. Provide a name and URL. Provide at most one icon value: icon_url, dashicon, emoji, gradient, icon { type, value }, or use_favicon.', 'my-apps' ),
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
