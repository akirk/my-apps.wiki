# my-apps/set-visible-ordered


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

**Type:** object

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| visible_ordered | array | Yes | Launcher app slugs that should be visible, in display order. Apps not listed are hidden. |  |

### visible_ordered

**Type:** array

Launcher app slugs that should be visible, in display order. Apps not listed are hidden.

### visible_ordered: List item

**Type:** string

<details>
<summary>Schema definition</summary>

```php
array(
    'type' => 'object',
    'required' => array(
        'visible_ordered',
    ),
    'properties' => array(
        'visible_ordered' => array(
            'type' => 'array',
            'description' => __('Launcher app slugs that should be visible, in display order. Apps not listed are hidden.','my-apps'),
            'items' => array(
                'type' => 'string',
            ),
        ),
    ),
    'additionalProperties' => false,
)
```

</details>

## Output Schema

**Type:** object

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| background | object | Yes | Current launcher background state. |  |
| visible_ordered | array | Yes | Visible launcher app slugs in display order. |  |
| apps | object | Yes | Apps available to the launcher, keyed by launcher app slug. |  |

### background

**Type:** object

Current launcher background state.

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| slug | string | Yes | The selected launcher background slug. |  |
| custom | string | No | Custom CSS background value, when the selected background is custom. |  |
| image_url | string | No | The selected custom background image URL. |  |
| attachment_id | integer | No | The selected custom background image attachment ID, when available. |  |
| valid_slugs | array | Yes | Preset background slugs accepted by the launcher background setter. |  |

### background.valid_slugs

**Type:** array

Preset background slugs accepted by the launcher background setter.

### background.valid_slugs: List item

**Type:** string

Allowed values: self::PRESET_BACKGROUNDS

### visible_ordered

**Type:** array

Visible launcher app slugs in display order.

### visible_ordered: List item

**Type:** string

### apps

**Type:** object

Apps available to the launcher, keyed by launcher app slug.

### apps: Additional field value

**Type:** object

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| name | string | Yes | The launcher app display name. |  |
| url | string | Yes | The launcher app URL. |  |
| source | string | Yes | Whether the app comes from plugin registration or launcher customization. | Allowed values: ["registered","custom"] |
| hidden | boolean | Yes | Whether the app is hidden from the launcher. |  |
| deletable | boolean | Yes | Whether the app can be deleted from launcher customization. |  |
| icon_customized | boolean | No | Whether the icon is customized by a launcher override. |  |
| icon | object | No |  |  |

### apps: Additional field value.icon

**Type:** object

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| type | string | Yes | The app icon representation type. | Allowed values: ["icon_url","dashicon","emoji","gradient","letter"] |
| value | string | Yes | The app icon value. |  |
| background | string | No | The generated letter icon background. |  |

<details>
<summary>Schema definition</summary>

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

</details>

## Metadata

**Instructions:** Use this when the user asks to reorder visible apps, hide multiple apps, or show only specific apps. First call my-apps/get-all to find app slugs and the current visible_ordered array. Pass visible_ordered as the complete desired visible slug list in display order; every app omitted from visible_ordered is hidden. Verify the response using visible_ordered and each app\

**Read-only:** No

**Destructive:** No

**Idempotent:** Yes

**REST API availability:** Yes

<details>
<summary>Metadata definition</summary>

```php
array(
    'annotations' => array(
        'instructions' => __('Use this when the user asks to reorder visible apps, hide multiple apps, or show only specific apps. First call my-apps/get-all to find app slugs and the current visible_ordered array. Pass visible_ordered as the complete desired visible slug list in display order; every app omitted from visible_ordered is hidden. Verify the response using visible_ordered and each app\'s hidden field.','my-apps'),
        'readonly' => false,
        'destructive' => false,
        'idempotent' => true,
    ),
    'show_in_rest' => true,
)
```

</details>

## Auto-generated Example

```php
$ability = wp_get_ability( 'my-apps/set-visible-ordered' );

if ( $ability ) {
    $input = array(
        'visible_ordered' => array(
            'Example',
        ),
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
