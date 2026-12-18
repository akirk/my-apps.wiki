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

**Type:** object

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| slug | string | Yes | The launcher app slug from my-apps/get-all. |  |
| revert | boolean | No | When true, remove the custom icon override and return to the app-provided icon. |  |
| icon | object | No | New icon value. Use icon type letter to force a generated letter icon. |  |
| icon_url | string | No | An image URL to use as the app icon. |  |
| dashicon | string | No | A WordPress Dashicon class, such as dashicons-admin-site. |  |
| emoji | string | No | An emoji to use as the app icon. |  |
| gradient | string | No | A safe CSS color or gradient used behind the default app glyph. |  |
| use_favicon | boolean | No | Use the app URL origin favicon when no other icon value is supplied. |  |

### icon

**Type:** object

New icon value. Use icon type letter to force a generated letter icon.

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| type | string | No | The icon representation type. | Allowed values: ["icon_url","dashicon","emoji","gradient","letter"] |
| value | string | No | The icon value for icon_url, dashicon, emoji, or gradient. |  |

<details>
<summary>Schema definition</summary>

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

**Instructions:** Use this when the user asks to change the icon for an existing My Apps launcher app. First call my-apps/get-all to find the slug. Provide exactly one icon value unless reverting.

**Read-only:** No

**Destructive:** No

**Idempotent:** No

**REST API availability:** Yes

<details>
<summary>Metadata definition</summary>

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

</details>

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
