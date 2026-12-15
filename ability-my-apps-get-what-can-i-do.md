
Returns the default My Apps What can I do? guide catalog for answering what users can do with WordPress.

## Ability

- Namespace: `my-apps`
- Name: `get-what-can-i-do`
- Label: `Get What Can I Do Guides`
- Category: `my-apps`
- Execute callback: `array($this,'ability_get_recipes')`
- Permission callback: `array($this,'can_use_customization_abilities')`
- REST API: `true`

## Input Schema

```php
array('type'=>'object','properties'=>array('slug'=>array('type'=>'string','description'=>__('Optional guide slug to return one guide.','my-apps'),),'query'=>array('type'=>'string','description'=>__('Optional search query matched against guide titles, descriptions, and steps.','my-apps'),),'limit'=>array('type'=>'integer','description'=>__('Optional maximum number of matching guides to return.','my-apps'),'minimum'=>1,),),'additionalProperties'=>false,)
```

## Output Schema

```php
self::recipes_output_schema()
```

## Metadata

```php
array('annotations'=>array('instructions'=>__('Use this when the user asks what they can do with WordPress, asks for activity ideas, or asks for What can I do? guide steps. This returns only the default recipes.json catalog; it does not include browser-local custom blueprints or alternate App Store catalog sources.','my-apps'),'readonly'=>true,'destructive'=>false,'idempotent'=>true,),'show_in_rest'=>true,)
```

## Files

- [class-my-apps.php:839](https://github.com/akirk/my-apps/blob/main/class-my-apps.php#L839)
```php
wp_register_ability(
			'my-apps/get-what-can-i-do',
			array(
				'label'               => __( 'Get What Can I Do Guides', 'my-apps' ),
				'description'         => __( 'Returns the default My Apps What can I do? guide catalog for answering what users can do with WordPress.', 'my-apps' ),
				'category'            => 'my-apps',
				'input_schema'        => array(
					'type'                 => 'object',
					'properties'           => array(
						'slug'  => array(
							'type'        => 'string',
							'description' => __( 'Optional guide slug to return one guide.', 'my-apps' ),
						),
						'query' => array(
							'type'        => 'string',
							'description' => __( 'Optional search query matched against guide titles, descriptions, and steps.', 'my-apps' ),
						),
						'limit' => array(
							'type'        => 'integer',
							'description' => __( 'Optional maximum number of matching guides to return.', 'my-apps' ),
							'minimum'     => 1,
						),
					),
					'additionalProperties' => false,
				),
				'output_schema'       => self::recipes_output_schema(),
				'execute_callback'    => array( $this, 'ability_get_recipes' ),
				'permission_callback' => array( $this, 'can_use_customization_abilities' ),
				'meta'                => array(
					'annotations'  => array(
						'instructions' => __( 'Use this when the user asks what they can do with WordPress, asks for activity ideas, or asks for What can I do? guide steps. This returns only the default recipes.json catalog; it does not include browser-local custom blueprints or alternate App Store catalog sources.', 'my-apps' ),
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
