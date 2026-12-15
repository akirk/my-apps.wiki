
Updates the My Apps launcher background preference.

## Ability

- Namespace: `my-apps`
- Name: `set-background`
- Label: `Set My Apps Background`
- Category: `my-apps`
- Execute callback: `array($this,'ability_set_background')`
- Permission callback: `array($this,'can_use_customization_abilities')`
- REST API: `true`

## Input Schema

```php
array('type'=>'object','required'=>array('background'),'properties'=>array('background'=>array('type'=>'string','description'=>__('A preset background slug, image attachment ID, remote image URL, or safe CSS color/gradient background.','my-apps'),),),'additionalProperties'=>false,)
```

## Output Schema

```php
self::background_output_schema()
```

## Metadata

```php
array('annotations'=>array('instructions'=>__('Use this when the user asks to change the My Apps launcher background. Pass one accepted background slug, an image attachment ID, a remote image URL, or a safe CSS color/gradient background.','my-apps'),'readonly'=>false,'destructive'=>false,'idempotent'=>false,),'show_in_rest'=>true,)
```

## Files

- [class-my-apps.php:934](https://github.com/akirk/my-apps/blob/main/class-my-apps.php#L934)
```php
wp_register_ability(
			'my-apps/set-background',
			array(
				'label'               => __( 'Set My Apps Background', 'my-apps' ),
				'description'         => __( 'Updates the My Apps launcher background preference.', 'my-apps' ),
				'category'            => 'my-apps',
				'input_schema'        => array(
					'type'                 => 'object',
					'required'             => array( 'background' ),
					'properties'           => array(
						'background' => array(
							'type'        => 'string',
							'description' => __( 'A preset background slug, image attachment ID, remote image URL, or safe CSS color/gradient background.', 'my-apps' ),
						),
					),
					'additionalProperties' => false,
				),
				'output_schema'       => self::background_output_schema(),
				'execute_callback'    => array( $this, 'ability_set_background' ),
				'permission_callback' => array( $this, 'can_use_customization_abilities' ),
				'meta'                => array(
					'annotations'  => array(
						'instructions' => __( 'Use this when the user asks to change the My Apps launcher background. Pass one accepted background slug, an image attachment ID, a remote image URL, or a safe CSS color/gradient background.', 'my-apps' ),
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
