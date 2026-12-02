# Abilities API Reference

The Abilities API (WordPress 6.9+, extended in 7.1) is a central registry of things a plugin can *do*, each with a typed input/output schema and a permission check. Registered abilities can be discovered and run from PHP, JavaScript, the REST API (`/wp-json/wp-abilities/v1/`), and AI agents via the WordPress MCP adapter.

Register an ability for any discrete action the plugin offers that another plugin, a script or an AI agent might want to call — "get report", "sync items", "export users". Don't register internal helpers.

## Hook Order

Categories must exist before the abilities that use them. Register each on its own hook — registering outside these hooks triggers `_doing_it_wrong()` and fails.

1. `wp_abilities_api_categories_init` — register categories.
2. `wp_abilities_api_init` — register abilities.

## Registration Class

```php
<?php

declare(strict_types=1);

namespace PluginName\Abilities;

use WP_Error;

final class Abilities {

	/**
	 * Hooks category and ability registration.
	 *
	 * @return void
	 */
	public static function register(): void {
		add_action( 'wp_abilities_api_categories_init', [ self::class, 'register_categories' ] );
		add_action( 'wp_abilities_api_init', [ self::class, 'register_abilities' ] );
	}

	/**
	 * Registers the plugin's ability category.
	 *
	 * @return void
	 */
	public static function register_categories(): void {
		wp_register_ability_category(
			'plugin-name',
			[
				'label'       => __( 'Plugin Name', 'plugin-name' ),
				'description' => __( 'Abilities provided by Plugin Name.', 'plugin-name' ),
			]
		);
	}

	/**
	 * Registers the plugin's abilities.
	 *
	 * @return void
	 */
	public static function register_abilities(): void {
		wp_register_ability(
			'plugin-name/get-items',
			[
				'label'               => __( 'Get items', 'plugin-name' ),
				'description'         => __( 'Returns published items, newest first.', 'plugin-name' ),
				'category'            => 'plugin-name',
				'input_schema'        => [
					'type'                 => 'object',
					'properties'           => [
						'limit' => [
							'type'        => 'integer',
							'description' => __( 'Maximum number of items to return.', 'plugin-name' ),
							'minimum'     => 1,
							'maximum'     => 100,
							'default'     => 10,
						],
					],
					'additionalProperties' => false,
				],
				'output_schema'       => [
					'type'  => 'array',
					'items' => [
						'type'       => 'object',
						'properties' => [
							'id'    => [ 'type' => 'integer' ],
							'title' => [ 'type' => 'string' ],
						],
					],
				],
				'execute_callback'    => [ self::class, 'get_items' ],
				'permission_callback' => [ self::class, 'can_read_items' ],
				'meta'                => [
					'annotations' => [
						'readonly'    => true,
						'destructive' => false,
						'idempotent'  => true,
					],
					// 7.1+: expose to every channel (REST, MCP). Also defaults show_in_rest to true.
					'public'      => true,
				],
			]
		);
	}

	/**
	 * Checks whether the current user may read items.
	 *
	 * @return bool True when allowed.
	 */
	public static function can_read_items(): bool {
		return current_user_can( 'read' );
	}

	/**
	 * Returns published items.
	 *
	 * @param array<string, mixed> $input Validated input matching the input schema.
	 *
	 * @return array<int, array{id: int, title: string}>|WP_Error Items, or an error.
	 */
	public static function get_items( array $input = [] ): array|WP_Error {
		$posts = get_posts(
			[
				'post_type'      => 'plugin_name_item',
				'post_status'    => 'publish',
				'posts_per_page' => (int) ( $input['limit'] ?? 10 ),
				'no_found_rows'  => true,
			]
		);

		return array_map(
			static fn( \WP_Post $post ): array => [
				'id'    => $post->ID,
				'title' => get_the_title( $post ),
			],
			$posts
		);
	}
}
```

Call `Abilities\Abilities::register();` from the `Plugin` class.

## Rules

- **`execute_callback` and `permission_callback` are both required.** Registration fails without a callable for each.
- **Exposure is not authorisation.** `meta.public` / `meta.show_in_rest` only control *where* an ability can be discovered and run. The `permission_callback` must still check capabilities — for write abilities use the specific capability (`edit_post`, a custom `plugin_name_manage_items`), not `read`.
- **Names are stable API.** Use `plugin-name/verb-noun` (lowercase, hyphenated, namespaced by the plugin slug). Renaming is a breaking change.
- **Always define `input_schema` and `output_schema`.** Core validates against them and agents rely on the descriptions to call the ability correctly. Set `additionalProperties: false` on input objects.
- **Annotate honestly.** `readonly: true` for reads; `destructive: true` for anything that deletes or overwrites; `idempotent: true` only if repeated calls with the same input have no extra effect.
- **Return `WP_Error`** for failures, never `false` or an exception.

## Exposure (WordPress 7.1)

| `meta` setting | Effect |
|---|---|
| neither set | Private: callable from PHP only. |
| `'public' => true` | Exposed to all channels; `show_in_rest` defaults to `true`. |
| `'show_in_rest' => false` with `'public' => true` | `show_in_rest` wins — public but not in REST. |

Resolution is `$meta['show_in_rest'] ?? $meta['public'] ?? false`. If the plugin must support WordPress 6.9–7.0, set `show_in_rest` explicitly instead of relying on `public`.

## Hooks (7.1)

- `wp_ability_validate_input` / `wp_ability_validate_output` — filters, args `( $is_valid, $value, $ability_name )`. Add extra validation beyond the schema.
- `wp_ability_invoked` — action, args `( $name, $input, $ability )`. Fires at the start of execution, *before* validation and permission checks, with raw input. Use for logging only — never trust the input here.
- `wp_before_execute_ability` / `wp_after_execute_ability` — now also receive the `WP_Ability` instance as a final argument.
- `wp_register_ability_args` — filter the args of any ability as it is registered.

## Calling an Ability

```php
$ability = wp_get_ability( 'plugin-name/get-items' );

if ( null === $ability ) {
	return;
}

$result = $ability->execute( [ 'limit' => 5 ] );

if ( is_wp_error( $result ) ) {
	// Handle validation, permission or execution failure.
}
```

## Testing

```php
public function test_get_items_ability_is_registered(): void {
	$this->assertTrue( wp_has_ability( 'plugin-name/get-items' ) );
}

public function test_get_items_requires_read_capability(): void {
	wp_set_current_user( 0 );

	$result = wp_get_ability( 'plugin-name/get-items' )->execute( [ 'limit' => 1 ] );

	$this->assertWPError( $result );
}
```

## Further Reading

- Abilities API handbook: https://developer.wordpress.org/apis/abilities-api/
- 7.1 public exposure flag: https://make.wordpress.org/core/2026/08/04/a-unified-public-exposure-flag-for-abilities-in-wordpress-7-1/
- 7.1 improvements (new hooks): https://make.wordpress.org/core/2026/07/31/abilities-api-improvements-in-wordpress-7-1/
