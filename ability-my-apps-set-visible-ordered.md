
Sets the visible My Apps launcher icons and their order.

## Ability

- Namespace: `my-apps`
- Name: `set-visible-ordered`
- Label: `Set My Apps Visible Ordered Apps`
- Category: `my-apps`
- Execute callback: `array($this,'ability_set_visible_ordered')`
- Permission callback: `array($this,'can_use_customization_abilities')`
- REST API: `true`

## Input Schema

```php
array('type'=>'object','required'=>array('visible_ordered'),'properties'=>array('visible_ordered'=>array('type'=>'array','description'=>__('Launcher app slugs that should be visible, in display order. Apps not listed are hidden.','my-apps'),'items'=>array('type'=>'string',),),),'additionalProperties'=>false,)
```

## Output Schema

```php
self::customization_output_schema()
```

## Metadata

```php
array('annotations'=>array('instructions'=>__('Use this when the user asks to reorder visible apps, hide multiple apps, or show only specific apps. First call my-apps/get-all to find app slugs and the current visible_ordered array. Pass visible_ordered as the complete desired visible slug list in display order; every app omitted from visible_ordered is hidden. Verify the response using visible_ordered and each app\'s hidden field.','my-apps'),'readonly'=>false,'destructive'=>false,'idempotent'=>true,),'show_in_rest'=>true,)
```

## Files

- [class-my-apps.php:1124](https://github.com/akirk/my-apps/blob/main/class-my-apps.php#L1124)
```php
wp_register_ability(
			'my-apps/set-visible-ordered',
			array(
				'label'               => __( 'Set My Apps Visible Ordered Apps', 'my-apps' ),
				'description'         => __( 'Sets the visible My Apps launcher icons and their order.', 'my-apps' ),
				'category'            => 'my-apps',
				'input_schema'        => array(
					'type'                 => 'object',
					'required'             => array( 'visible_ordered' ),
					'properties'           => array(
						'visible_ordered' => array(
							'type'        => 'array',
							'description' => __( 'Launcher app slugs that should be visible, in display order. Apps not listed are hidden.', 'my-apps' ),
							'items'       => array(
								'type' => 'string',
							),
						),
					),
					'additionalProperties' => false,
				),
				'output_schema'       => self::customization_output_schema(),
				'execute_callback'    => array( $this, 'ability_set_visible_ordered' ),
				'permission_callback' => array( $this, 'can_use_customization_abilities' ),
				'meta'                => array(
					'annotations'  => array(
						'instructions' => __( 'Use this when the user asks to reorder visible apps, hide multiple apps, or show only specific apps. First call my-apps/get-all to find app slugs and the current visible_ordered array. Pass visible_ordered as the complete desired visible slug list in display order; every app omitted from visible_ordered is hidden. Verify the response using visible_ordered and each app\'s hidden field.', 'my-apps' ),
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
