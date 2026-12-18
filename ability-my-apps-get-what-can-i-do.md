# my-apps/get-what-can-i-do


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

**Type:** object

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| slug | string | No | Optional guide slug to return one guide. |  |
| query | string | No | Optional search query matched against guide titles, descriptions, and steps. |  |
| limit | integer | No | Optional maximum number of matching guides to return. | Minimum: 1 |

<details>
<summary>Schema definition</summary>

```php
array(
    'type' => 'object',
    'properties' => array(
        'slug' => array(
            'type' => 'string',
            'description' => __('Optional guide slug to return one guide.','my-apps'),
        ),
        'query' => array(
            'type' => 'string',
            'description' => __('Optional search query matched against guide titles, descriptions, and steps.','my-apps'),
        ),
        'limit' => array(
            'type' => 'integer',
            'description' => __('Optional maximum number of matching guides to return.','my-apps'),
            'minimum' => 1,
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
| source | object | Yes |  |  |
| count | integer | Yes | The number of guides returned. |  |
| guides | object | Yes | Default What can I do? guide entries keyed by guide slug. |  |

### source

**Type:** object

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| url | string | Yes | The default recipes.json URL used for this response. |  |
| default_only | boolean | Yes | Whether the response is limited to the default published guide catalog. |  |
| custom_overrides_included | boolean | Yes | Whether browser-local custom blueprints or alternate catalog source overrides are included. |  |

### guides

**Type:** object

Default What can I do? guide entries keyed by guide slug.

### guides: Additional field value

**Type:** object

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| title | string | Yes | The guide title. |  |
| tagline | string | No | A short guide summary. |  |
| description | string | No | The guide description. |  |
| icon | string | No | The guide icon. |  |
| gradient | string | No | The guide display gradient. |  |
| learn_more | string | No | A URL with more information about the guide. |  |
| core_wordpress | boolean | No | Whether the guide primarily uses core WordPress features. |  |
| context | string | No | The environment where the whole guide applies. | Allowed values: ["self-hosted","playground","my-wordpress-net"] |
| steps | array | Yes | Guide steps. |  |

### guides: Additional field value.steps

**Type:** array

Guide steps.

### guides: Additional field value.steps: List item

**Type:** object

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| type | string | Yes | The guide step type. | Allowed values: ["app","plugin","github","note"] |
| title | string | Yes | The guide step title. |  |
| description | string | No | The guide step description. |  |
| optional | boolean | No | Whether the guide step is optional. |  |
| context | string | No | The environment where the step applies. | Allowed values: ["self-hosted","playground","my-wordpress-net"] |
| path | string | No | The app blueprint path for app steps. |  |
| slug | string | No | The WordPress.org plugin slug for plugin steps. |  |
| repo | string | No | The GitHub repository for GitHub plugin steps. |  |
| url | string | No | A supporting URL for the step. |  |
| url_label | string | No | The label for the supporting URL. |  |
| action | string | No | An action the app can run for the step, such as downloading a site backup. | Allowed values: ["backup-site"] |
| action_label | string | No | The label for the step action. |  |

<details>
<summary>Schema definition</summary>

```php
array(
    'type' => 'object',
    'required' => array(
        'source',
        'count',
        'guides',
    ),
    'properties' => array(
        'source' => array(
            'type' => 'object',
            'required' => array(
                'url',
                'default_only',
                'custom_overrides_included',
            ),
            'properties' => array(
                'url' => array(
                    'type' => 'string',
                    'description' => __('The default recipes.json URL used for this response.','my-apps'),
                ),
                'default_only' => array(
                    'type' => 'boolean',
                    'description' => __('Whether the response is limited to the default published guide catalog.','my-apps'),
                ),
                'custom_overrides_included' => array(
                    'type' => 'boolean',
                    'description' => __('Whether browser-local custom blueprints or alternate catalog source overrides are included.','my-apps'),
                ),
            ),
            'additionalProperties' => false,
        ),
        'count' => array(
            'type' => 'integer',
            'description' => __('The number of guides returned.','my-apps'),
        ),
        'guides' => array(
            'type' => 'object',
            'description' => __('Default What can I do? guide entries keyed by guide slug.','my-apps'),
            'additionalProperties' => array(
                'type' => 'object',
                'required' => array(
                    'title',
                    'steps',
                ),
                'properties' => array(
                    'title' => array(
                        'type' => 'string',
                        'description' => __('The guide title.','my-apps'),
                    ),
                    'tagline' => array(
                        'type' => 'string',
                        'description' => __('A short guide summary.','my-apps'),
                    ),
                    'description' => array(
                        'type' => 'string',
                        'description' => __('The guide description.','my-apps'),
                    ),
                    'icon' => array(
                        'type' => 'string',
                        'description' => __('The guide icon.','my-apps'),
                    ),
                    'gradient' => array(
                        'type' => 'string',
                        'description' => __('The guide display gradient.','my-apps'),
                    ),
                    'learn_more' => array(
                        'type' => 'string',
                        'description' => __('A URL with more information about the guide.','my-apps'),
                    ),
                    'core_wordpress' => array(
                        'type' => 'boolean',
                        'description' => __('Whether the guide primarily uses core WordPress features.','my-apps'),
                    ),
                    'context' => array(
                        'type' => 'string',
                        'enum' => array(
                            'self-hosted',
                            'playground',
                            'my-wordpress-net',
                        ),
                        'description' => __('The environment where the whole guide applies.','my-apps'),
                    ),
                    'steps' => array(
                        'type' => 'array',
                        'description' => __('Guide steps.','my-apps'),
                        'items' => array(
                            'type' => 'object',
                            'required' => array(
                                'type',
                                'title',
                            ),
                            'properties' => array(
                                'type' => array(
                                    'type' => 'string',
                                    'enum' => array(
                                        'app',
                                        'plugin',
                                        'github',
                                        'note',
                                    ),
                                    'description' => __('The guide step type.','my-apps'),
                                ),
                                'title' => array(
                                    'type' => 'string',
                                    'description' => __('The guide step title.','my-apps'),
                                ),
                                'description' => array(
                                    'type' => 'string',
                                    'description' => __('The guide step description.','my-apps'),
                                ),
                                'optional' => array(
                                    'type' => 'boolean',
                                    'description' => __('Whether the guide step is optional.','my-apps'),
                                ),
                                'context' => array(
                                    'type' => 'string',
                                    'enum' => array(
                                        'self-hosted',
                                        'playground',
                                        'my-wordpress-net',
                                    ),
                                    'description' => __('The environment where the step applies.','my-apps'),
                                ),
                                'path' => array(
                                    'type' => 'string',
                                    'description' => __('The app blueprint path for app steps.','my-apps'),
                                ),
                                'slug' => array(
                                    'type' => 'string',
                                    'description' => __('The WordPress.org plugin slug for plugin steps.','my-apps'),
                                ),
                                'repo' => array(
                                    'type' => 'string',
                                    'description' => __('The GitHub repository for GitHub plugin steps.','my-apps'),
                                ),
                                'url' => array(
                                    'type' => 'string',
                                    'description' => __('A supporting URL for the step.','my-apps'),
                                ),
                                'url_label' => array(
                                    'type' => 'string',
                                    'description' => __('The label for the supporting URL.','my-apps'),
                                ),
                                'action' => array(
                                    'type' => 'string',
                                    'enum' => array(
                                        'backup-site',
                                    ),
                                    'description' => __('An action the app can run for the step, such as downloading a site backup.','my-apps'),
                                ),
                                'action_label' => array(
                                    'type' => 'string',
                                    'description' => __('The label for the step action.','my-apps'),
                                ),
                            ),
                            'additionalProperties' => false,
                        ),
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

**Instructions:** Use this when the user asks what they can do with WordPress, asks for activity ideas, or asks for What can I do? guide steps. This returns only the default recipes.json catalog; it does not include browser-local custom blueprints or alternate App Store catalog sources.

**Read-only:** Yes

**Destructive:** No

**Idempotent:** Yes

**REST API availability:** Yes

<details>
<summary>Metadata definition</summary>

```php
array(
    'annotations' => array(
        'instructions' => __('Use this when the user asks what they can do with WordPress, asks for activity ideas, or asks for What can I do? guide steps. This returns only the default recipes.json catalog; it does not include browser-local custom blueprints or alternate App Store catalog sources.','my-apps'),
        'readonly' => true,
        'destructive' => false,
        'idempotent' => true,
    ),
    'show_in_rest' => true,
)
```

</details>

## Auto-generated Example

```php
$ability = wp_get_ability( 'my-apps/get-what-can-i-do' );

if ( $ability ) {
    $input = (object) array();
    $result = $ability->execute( $input );

    if ( is_wp_error( $result ) ) {
        // Handle the error.
    } else {
        // Use the result.
    }
}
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
