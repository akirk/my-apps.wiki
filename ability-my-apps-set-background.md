# my-apps/set-background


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

**Type:** object

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| background | string | Yes | A preset background slug, image attachment ID, remote image URL, or safe CSS color/gradient background. |  |

<details>
<summary>Schema definition</summary>

```php
array(
    'type' => 'object',
    'required' => array(
        'background',
    ),
    'properties' => array(
        'background' => array(
            'type' => 'string',
            'description' => __('A preset background slug, image attachment ID, remote image URL, or safe CSS color/gradient background.','my-apps'),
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

<details>
<summary>Schema definition</summary>

```php
array(
    'type' => 'object',
    'required' => array(
        'background',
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
    ),
    'additionalProperties' => false,
)
```

</details>

## Metadata

**Instructions:** Use this when the user asks to change the My Apps launcher background. Pass one accepted background slug, an image attachment ID, a remote image URL, or a safe CSS color/gradient background.

**Read-only:** No

**Destructive:** No

**Idempotent:** No

**REST API availability:** Yes

<details>
<summary>Metadata definition</summary>

```php
array(
    'annotations' => array(
        'instructions' => __('Use this when the user asks to change the My Apps launcher background. Pass one accepted background slug, an image attachment ID, a remote image URL, or a safe CSS color/gradient background.','my-apps'),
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
$ability = wp_get_ability( 'my-apps/set-background' );

if ( $ability ) {
    $input = array(
        'background' => 'Example',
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
