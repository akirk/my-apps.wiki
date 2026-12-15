
Returns the full My Apps launcher state, including background, visible app order, and app metadata.

## Ability

- Namespace: `my-apps`
- Name: `get-all`
- Label: `Get All My Apps State`
- Category: `my-apps`
- Execute callback: `array($this,'ability_get_all')`
- Permission callback: `array($this,'can_use_customization_abilities')`
- REST API: `true`

## Output Schema

```php
self::customization_output_schema()
```

## Metadata

```php
array('annotations'=>array('instructions'=>__('Use this before answering questions about the user\'s My Apps launcher, launcher apps, visible app order, hidden apps, app icons, app links, or background. The result is the full current launcher state; use visible_ordered for display order and each app\'s hidden field for visibility.','my-apps'),'readonly'=>true,'destructive'=>false,'idempotent'=>true,),'show_in_rest'=>true,)
```

## Files

- [class-my-apps.php:818](https://github.com/akirk/my-apps/blob/main/class-my-apps.php#L818)
```php
wp_register_ability(
			'my-apps/get-all',
			array(
				'label'               => __( 'Get All My Apps State', 'my-apps' ),
				'description'         => __( 'Returns the full My Apps launcher state, including background, visible app order, and app metadata.', 'my-apps' ),
				'category'            => 'my-apps',
				'output_schema'       => self::customization_output_schema(),
				'execute_callback'    => array( $this, 'ability_get_all' ),
				'permission_callback' => array( $this, 'can_use_customization_abilities' ),
				'meta'                => array(
					'annotations'  => array(
						'instructions' => __( 'Use this before answering questions about the user\'s My Apps launcher, launcher apps, visible app order, hidden apps, app icons, app links, or background. The result is the full current launcher state; use visible_ordered for display order and each app\'s hidden field for visibility.', 'my-apps' ),
						'readonly'     => true,
						'destructive'  => false,
						'idempotent'   => true,
					),
					'show_in_rest' => true,
				),
			)
		)
```



[← All Hooks](Hooks)
