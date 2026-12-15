## Ability

- Namespace: `my-apps`
- Name: `search-app-store`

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
							'minimum'
// ...
```



[← All Hooks](Hooks)
