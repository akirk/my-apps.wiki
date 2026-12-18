# my-apps/search-app-store


Find apps and curated plugins in the My Apps App Store, with installation links.

## Ability

- Namespace: `my-apps`
- Name: `search-app-store`
- Label: `Search My Apps App Store`
- Category: `my-apps`
- Execute callback: `array($this,'ability_search_app_store')`
- Permission callback: `array($this,'can_use_customization_abilities')`
- REST API: `true`

## Input Schema

**Type:** object

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| query | string | No | Optional search query matched against app titles, descriptions, authors, categories, paths, plugin slugs, and GitHub repositories. By default, whitespace-separated terms use OR matching; set query_mode to all for AND matching or phrase for a literal phrase. Use keywords without Boolean operators. |  |
| query_mode | string | No | Search matching mode: any matches at least one whitespace-separated term (OR), all requires every term (AND), and phrase matches the entire query literally. Matching is case-insensitive and uses substrings. | Allowed values: ["any","all","phrase"]; Default: any |
| category | string | No | Optional App Store category to return, such as Apps, AI, Media, Productivity, Social, Utility, Custom, or Other Plugins. |  |
| type | string | No | Optional entry type filter. Use app for blueprint apps, plugin for curated plugin recommendations, or all. | Allowed values: ["all","app","plugin"] |
| include_plugins | boolean | No | Whether to include curated plugin recommendations. Defaults to the current My Apps simplified WordPress mode setting. |  |
| limit | integer | No | Optional maximum number of matching App Store entries to return. | Minimum: 1 |

<details>
<summary>Schema definition</summary>

```php
array(
    'type' => 'object',
    'properties' => array(
        'query' => array(
            'type' => 'string',
            'description' => __('Optional search query matched against app titles, descriptions, authors, categories, paths, plugin slugs, and GitHub repositories. By default, whitespace-separated terms use OR matching; set query_mode to all for AND matching or phrase for a literal phrase. Use keywords without Boolean operators.','my-apps'),
        ),
        'query_mode' => array(
            'type' => 'string',
            'enum' => array(
                'any',
                'all',
                'phrase',
            ),
            'default' => 'any',
            'description' => __('Search matching mode: any matches at least one whitespace-separated term (OR), all requires every term (AND), and phrase matches the entire query literally. Matching is case-insensitive and uses substrings.','my-apps'),
        ),
        'category' => array(
            'type' => 'string',
            'description' => __('Optional App Store category to return, such as Apps, AI, Media, Productivity, Social, Utility, Custom, or Other Plugins.','my-apps'),
        ),
        'type' => array(
            'type' => 'string',
            'enum' => array(
                'all',
                'app',
                'plugin',
            ),
            'description' => __('Optional entry type filter. Use app for blueprint apps, plugin for curated plugin recommendations, or all.','my-apps'),
        ),
        'include_plugins' => array(
            'type' => 'boolean',
            'description' => __('Whether to include curated plugin recommendations. Defaults to the current My Apps simplified WordPress mode setting.','my-apps'),
        ),
        'limit' => array(
            'type' => 'integer',
            'description' => __('Optional maximum number of matching App Store entries to return.','my-apps'),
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
| count | integer | Yes | The number of App Store entries returned. |  |
| categories | array | Yes | Categories available in the returned App Store catalog. |  |
| entries | object | Yes | App Store entries keyed by App Store path. |  |
| warnings | array | No | Non-fatal catalog loading warnings. |  |

### source

**Type:** object

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| app_store_url | string | Yes | The My Apps App Store URL. |  |
| apps_url | string | Yes | The default apps.json URL used for this response. |  |
| plugins_url | string | Yes | The default plugins.json URL used for plugin recommendations. |  |
| default_only | boolean | Yes | Whether the response is limited to the default published App Store catalog. |  |
| custom_overrides_included | boolean | Yes | Whether browser-local custom blueprints are included. |  |
| alternate_sources_included | boolean | Yes | Whether browser-local alternate App Store catalog sources are included. |  |
| plugin_recommendations_included | boolean | Yes | Whether curated plugin recommendations are included in entries. |  |
| plugin_recommendations_hidden_by_setting | boolean | Yes | Whether My Apps simplified WordPress mode currently hides plugin recommendations in the UI by default. |  |

### categories

**Type:** array

Categories available in the returned App Store catalog.

### categories: List item

**Type:** string

### entries

**Type:** object

App Store entries keyed by App Store path.

### entries: Additional field value

**Type:** object

Additional fields are not allowed.

| Field | Type | Required | Description | Constraints |
| --- | --- | --- | --- | --- |
| type | string | Yes | Whether this entry is a blueprint app or curated plugin recommendation. | Allowed values: ["app","plugin"] |
| source | string | Yes | The catalog source for this entry. | Allowed values: ["app-store","wp.org","github","url"] |
| path | string | Yes | The App Store path used for deep links. |  |
| title | string | Yes | The App Store entry title. |  |
| description | string | Yes | The App Store entry description. |  |
| author | string | No | The App Store entry author. |  |
| categories | array | Yes | The App Store entry categories. |  |
| blueprint_url | string | No | The WordPress Playground blueprint URL for app entries. |  |
| detail_url | string | Yes | The My Apps App Store detail URL. |  |
| slug | string | No | The WordPress.org plugin slug for wp.org plugin entries. |  |
| repo | string | No | The GitHub repository for GitHub plugin entries. |  |
| ref | string | No | The Git ref for GitHub plugin entries. |  |
| ref_type | string | No | The Git ref type for GitHub plugin entries. | Allowed values: ["branch","tag","commit"] |
| source_url | string | No | The public source URL for app and plugin entries. |  |
| install_url | string | No | Apps: site URL to confirm installation or open if installed. Plugins: source or plugin-information URL. |  |
| landing_page | string | No | The suggested site-relative landing page after installation. |  |
| launcher_url | string | No | The launcher URL used to detect or open an installed plugin-provided app. |  |
| replaces | array | No | Plugin directory slugs of earlier names of this app. An installed plugin under one of them is offered this app as its update. |  |

### entries: Additional field value.categories

**Type:** array

The App Store entry categories.

### entries: Additional field value.categories: List item

**Type:** string

### entries: Additional field value.replaces

**Type:** array

Plugin directory slugs of earlier names of this app. An installed plugin under one of them is offered this app as its update.

### entries: Additional field value.replaces: List item

**Type:** string

### warnings

**Type:** array

Non-fatal catalog loading warnings.

### warnings: List item

**Type:** string

<details>
<summary>Schema definition</summary>

```php
array(
    'type' => 'object',
    'required' => array(
        'source',
        'count',
        'categories',
        'entries',
    ),
    'properties' => array(
        'source' => array(
            'type' => 'object',
            'required' => array(
                'app_store_url',
                'apps_url',
                'plugins_url',
                'default_only',
                'custom_overrides_included',
                'alternate_sources_included',
                'plugin_recommendations_included',
                'plugin_recommendations_hidden_by_setting',
            ),
            'properties' => array(
                'app_store_url' => array(
                    'type' => 'string',
                    'description' => __('The My Apps App Store URL.','my-apps'),
                ),
                'apps_url' => array(
                    'type' => 'string',
                    'description' => __('The default apps.json URL used for this response.','my-apps'),
                ),
                'plugins_url' => array(
                    'type' => 'string',
                    'description' => __('The default plugins.json URL used for plugin recommendations.','my-apps'),
                ),
                'default_only' => array(
                    'type' => 'boolean',
                    'description' => __('Whether the response is limited to the default published App Store catalog.','my-apps'),
                ),
                'custom_overrides_included' => array(
                    'type' => 'boolean',
                    'description' => __('Whether browser-local custom blueprints are included.','my-apps'),
                ),
                'alternate_sources_included' => array(
                    'type' => 'boolean',
                    'description' => __('Whether browser-local alternate App Store catalog sources are included.','my-apps'),
                ),
                'plugin_recommendations_included' => array(
                    'type' => 'boolean',
                    'description' => __('Whether curated plugin recommendations are included in entries.','my-apps'),
                ),
                'plugin_recommendations_hidden_by_setting' => array(
                    'type' => 'boolean',
                    'description' => __('Whether My Apps simplified WordPress mode currently hides plugin recommendations in the UI by default.','my-apps'),
                ),
            ),
            'additionalProperties' => false,
        ),
        'count' => array(
            'type' => 'integer',
            'description' => __('The number of App Store entries returned.','my-apps'),
        ),
        'categories' => array(
            'type' => 'array',
            'description' => __('Categories available in the returned App Store catalog.','my-apps'),
            'items' => array(
                'type' => 'string',
            ),
        ),
        'entries' => array(
            'type' => 'object',
            'description' => __('App Store entries keyed by App Store path.','my-apps'),
            'additionalProperties' => array(
                'type' => 'object',
                'required' => array(
                    'type',
                    'source',
                    'path',
                    'title',
                    'description',
                    'categories',
                    'detail_url',
                ),
                'properties' => array(
                    'type' => array(
                        'type' => 'string',
                        'enum' => array(
                            'app',
                            'plugin',
                        ),
                        'description' => __('Whether this entry is a blueprint app or curated plugin recommendation.','my-apps'),
                    ),
                    'source' => array(
                        'type' => 'string',
                        'enum' => array(
                            'app-store',
                            'wp.org',
                            'github',
                            'url',
                        ),
                        'description' => __('The catalog source for this entry.','my-apps'),
                    ),
                    'path' => array(
                        'type' => 'string',
                        'description' => __('The App Store path used for deep links.','my-apps'),
                    ),
                    'title' => array(
                        'type' => 'string',
                        'description' => __('The App Store entry title.','my-apps'),
                    ),
                    'description' => array(
                        'type' => 'string',
                        'description' => __('The App Store entry description.','my-apps'),
                    ),
                    'author' => array(
                        'type' => 'string',
                        'description' => __('The App Store entry author.','my-apps'),
                    ),
                    'categories' => array(
                        'type' => 'array',
                        'description' => __('The App Store entry categories.','my-apps'),
                        'items' => array(
                            'type' => 'string',
                        ),
                    ),
                    'blueprint_url' => array(
                        'type' => 'string',
                        'description' => __('The WordPress Playground blueprint URL for app entries.','my-apps'),
                    ),
                    'detail_url' => array(
                        'type' => 'string',
                        'description' => __('The My Apps App Store detail URL.','my-apps'),
                    ),
                    'slug' => array(
                        'type' => 'string',
                        'description' => __('The WordPress.org plugin slug for wp.org plugin entries.','my-apps'),
                    ),
                    'repo' => array(
                        'type' => 'string',
                        'description' => __('The GitHub repository for GitHub plugin entries.','my-apps'),
                    ),
                    'ref' => array(
                        'type' => 'string',
                        'description' => __('The Git ref for GitHub plugin entries.','my-apps'),
                    ),
                    'ref_type' => array(
                        'type' => 'string',
                        'enum' => array(
                            'branch',
                            'tag',
                            'commit',
                        ),
                        'description' => __('The Git ref type for GitHub plugin entries.','my-apps'),
                    ),
                    'source_url' => array(
                        'type' => 'string',
                        'description' => __('The public source URL for app and plugin entries.','my-apps'),
                    ),
                    'install_url' => array(
                        'type' => 'string',
                        'description' => __('Apps: site URL to confirm installation or open if installed. Plugins: source or plugin-information URL.','my-apps'),
                    ),
                    'landing_page' => array(
                        'type' => 'string',
                        'description' => __('The suggested site-relative landing page after installation.','my-apps'),
                    ),
                    'launcher_url' => array(
                        'type' => 'string',
                        'description' => __('The launcher URL used to detect or open an installed plugin-provided app.','my-apps'),
                    ),
                    'replaces' => array(
                        'type' => 'array',
                        'items' => array(
                            'type' => 'string',
                        ),
                        'description' => __('Plugin directory slugs of earlier names of this app. An installed plugin under one of them is offered this app as its update.','my-apps'),
                    ),
                ),
                'additionalProperties' => false,
            ),
        ),
        'warnings' => array(
            'type' => 'array',
            'description' => __('Non-fatal catalog loading warnings.','my-apps'),
            'items' => array(
                'type' => 'string',
            ),
        ),
    ),
    'additionalProperties' => false,
)
```

</details>

## Metadata

**Instructions:** For app installation requests, link or navigate to install_url; My Apps handles confirmation and opening. Do not claim installation completed. For plugins, use detail_url for installation. Default catalog only; excludes browser-local blueprints and alternate sources.

**Read-only:** Yes

**Destructive:** No

**Idempotent:** Yes

**REST API availability:** Yes

<details>
<summary>Metadata definition</summary>

```php
array(
    'annotations' => array(
        'instructions' => __('For app installation requests, link or navigate to install_url; My Apps handles confirmation and opening. Do not claim installation completed. For plugins, use detail_url for installation. Default catalog only; excludes browser-local blueprints and alternate sources.','my-apps'),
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
$ability = wp_get_ability( 'my-apps/search-app-store' );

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

- [class-my-apps.php:879](https://github.com/akirk/my-apps/blob/main/class-my-apps.php#L879)
```php
wp_register_ability(
			'my-apps/search-app-store',
			array(
				'label'               => __( 'Search My Apps App Store', 'my-apps' ),
				'description'         => __( 'Find apps and curated plugins in the My Apps App Store, with installation links.', 'my-apps' ),
				'category'            => 'my-apps',
				'input_schema'        => array(
					'type'                 => 'object',
					'properties'           => array(
						'query'           => array(
							'type'        => 'string',
							'description' => __( 'Optional search query matched against app titles, descriptions, authors, categories, paths, plugin slugs, and GitHub repositories. By default, whitespace-separated terms use OR matching; set query_mode to all for AND matching or phrase for a literal phrase. Use keywords without Boolean operators.', 'my-apps' ),
						),
						'query_mode'      => array(
							'type'        => 'string',
							'enum'        => array( 'any', 'all', 'phrase' ),
							'default'     => 'any',
							'description' => __( 'Search matching mode: any matches at least one whitespace-separated term (OR), all requires every term (AND), and phrase matches the entire query literally. Matching is case-insensitive and uses substrings.', 'my-apps' ),
						),
						'category'        => array(
							'type'        => 'string',
							'description' => __( 'Optional App Store category to return, such as Apps, AI, Media, Productivity, Social, Utility, Custom, or Other Plugins.', 'my-apps' ),
						),
						'type'            => array(
							'type'        => 'string',
							'enum'        => array( 'all', 'app', 'plugin' ),
							'description' => __( 'Optional entry type filter. Use app for blueprint apps, plugin for curated plugin recommendations, or all.', 'my-apps' ),
						),
						'include_plugins' => array(
							'type'        => 'boolean',
							'description' => __( 'Whether to include curated plugin recommendations. Defaults to the current My Apps simplified WordPress mode setting.', 'my-apps' ),
						),
						'limit'           => array(
							'type'        => 'integer',
							'description' => __( 'Optional maximum number of matching App Store entries to return.', 'my-apps' ),
							'minimum'     => 1,
						),
					),
					'additionalProperties' => false,
				),
				'output_schema'       => self::app_store_output_schema(),
				'execute_callback'    => array( $this, 'ability_search_app_store' ),
				'permission_callback' => array( $this, 'can_use_customization_abilities' ),
				'meta'                => array(
					'annotations'  => array(
						'instructions' => __( 'For app installation requests, link or navigate to install_url; My Apps handles confirmation and opening. Do not claim installation completed. For plugins, use detail_url for installation. Default catalog only; excludes browser-local blueprints and alternate sources.', 'my-apps' ),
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
