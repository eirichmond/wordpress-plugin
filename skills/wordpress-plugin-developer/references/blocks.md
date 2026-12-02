# Blocks Reference

Full templates for custom Gutenberg blocks including block.json, editor components, server-side rendering, and the Interactivity API.

## block.json Template

Every block must have a `block.json` file. This is the canonical way to register blocks.

```json
{
    "$schema": "https://schemas.wp.org/trunk/block.json",
    "apiVersion": 3,
    "name": "plugin-name/example-block",
    "version": "1.0.0",
    "title": "Example Block",
    "category": "widgets",
    "icon": "smiley",
    "description": "An example block for demonstration.",
    "keywords": [ "example", "demo" ],
    "supports": {
        "html": false,
        "color": {
            "background": true,
            "text": true,
            "link": true
        },
        "spacing": {
            "margin": true,
            "padding": true,
            "blockGap": true
        },
        "typography": {
            "fontSize": true,
            "lineHeight": true
        },
        "align": [ "wide", "full" ]
    },
    "attributes": {
        "heading": {
            "type": "string",
            "default": ""
        },
        "count": {
            "type": "number",
            "default": 3
        },
        "showDate": {
            "type": "boolean",
            "default": true
        }
    },
    "textdomain": "plugin-name",
    "editorScript": "file:./index.js",
    "editorStyle": "file:./index.css",
    "style": "file:./style-index.css",
    "render": "file:./render.php",
    "viewScript": "file:./view.js"
}
```

## index.js (Entry Point)

```js
import { registerBlockType } from '@wordpress/blocks';
import Edit from './edit';
import save from './save';
import metadata from './block.json';
import './style.scss';
import './editor.scss';

registerBlockType( metadata.name, {
    edit: Edit,
    save,
} );
```

## edit.js (Editor Component)

```jsx
import { __ } from '@wordpress/i18n';
import {
    useBlockProps,
    InspectorControls,
    RichText,
} from '@wordpress/block-editor';
import {
    PanelBody,
    RangeControl,
    ToggleControl,
} from '@wordpress/components';

export default function Edit( { attributes, setAttributes } ) {
    const { heading, count, showDate } = attributes;
    const blockProps = useBlockProps();

    return (
        <>
            <InspectorControls>
                <PanelBody title={ __( 'Settings', 'plugin-name' ) }>
                    <RangeControl
                        label={ __( 'Number of items', 'plugin-name' ) }
                        value={ count }
                        onChange={ ( value ) => setAttributes( { count: value } ) }
                        min={ 1 }
                        max={ 10 }
                    />
                    <ToggleControl
                        label={ __( 'Show date', 'plugin-name' ) }
                        checked={ showDate }
                        onChange={ ( value ) => setAttributes( { showDate: value } ) }
                    />
                </PanelBody>
            </InspectorControls>
            <div { ...blockProps }>
                <RichText
                    tagName="h2"
                    value={ heading }
                    onChange={ ( value ) => setAttributes( { heading: value } ) }
                    placeholder={ __( 'Enter heading…', 'plugin-name' ) }
                />
                <p>{ __( 'Block preview content here.', 'plugin-name' ) }</p>
            </div>
        </>
    );
}
```

## save.js (Static Blocks)

For blocks with static content saved to the database:

```jsx
import { useBlockProps, RichText } from '@wordpress/block-editor';

export default function save( { attributes } ) {
    const { heading } = attributes;
    const blockProps = useBlockProps.save();

    return (
        <div { ...blockProps }>
            <RichText.Content tagName="h2" value={ heading } />
        </div>
    );
}
```

For **dynamic blocks** (server-rendered), return `null` from save:

```jsx
export default function save() {
    return null;
}
```

## render.php (Dynamic Block Rendering)

For dynamic blocks, use `render.php` referenced in block.json. This file receives `$attributes`, `$content`, and `$block` variables automatically.

```php
<?php
/**
 * Render callback for the example block.
 *
 * @param array    $attributes Block attributes.
 * @param string   $content    Block content.
 * @param WP_Block $block      Block instance.
 */

declare(strict_types=1);

$heading   = $attributes['heading'] ?? '';
$count     = $attributes['count'] ?? 3;
$show_date = $attributes['showDate'] ?? true;

$query = new WP_Query( [
    'post_type'      => 'post',
    'posts_per_page' => $count,
    'post_status'    => 'publish',
] );

if ( ! $query->have_posts() ) {
    return;
}
?>
<div <?php echo get_block_wrapper_attributes(); ?>>
    <?php if ( $heading ) : ?>
        <h2><?php echo wp_kses_post( $heading ); ?></h2>
    <?php endif; ?>

    <ul>
        <?php while ( $query->have_posts() ) : ?>
            <?php $query->the_post(); ?>
            <li>
                <a href="<?php the_permalink(); ?>"><?php the_title(); ?></a>
                <?php if ( $show_date ) : ?>
                    <time datetime="<?php echo esc_attr( get_the_date( 'c' ) ); ?>">
                        <?php echo esc_html( get_the_date() ); ?>
                    </time>
                <?php endif; ?>
            </li>
        <?php endwhile; ?>
    </ul>
</div>
<?php
wp_reset_postdata();
```

## Server-Side Block Registration

```php
add_action( 'init', static function (): void {
    // Register all blocks from the build directory.
    // Each subdirectory with a block.json gets registered.
    $blocks = glob( PLUGIN_NAME_DIR . 'build/*/block.json' );

    foreach ( $blocks as $block_json ) {
        register_block_type( dirname( $block_json ) );
    }
} );
```

Or register a single block:

```php
register_block_type( PLUGIN_NAME_DIR . 'build/example-block' );
```

## The Iframed Editor (WordPress 7.1+)

Since WordPress 7.1 the post editor is **always** rendered in an iframe — regardless of theme type, the `apiVersion` of registered blocks, or legacy meta boxes. (In 7.0 it was only iframed when every block was `apiVersion` 3+.) Blocks and editor plugins must work inside it:

- **Use `apiVersion: 3`** in every `block.json` and always spread `useBlockProps()` onto the block's root element.
- **Never reach for the global `document` or `window`** to touch editor content. In editor code they point at the admin page, not the canvas. Get the right document from an element inside the canvas:

```jsx
import { useRefEffect } from '@wordpress/compose';
import { useBlockProps } from '@wordpress/block-editor';

export default function Edit() {
	// useRefEffect attaches on mount and cleans up on unmount.
	const ref = useRefEffect( ( element ) => {
		// The canvas document and window — not the admin page's globals.
		const { ownerDocument } = element;
		const { defaultView } = ownerDocument;

		const onResize = () => {
			// e.g. recalculate layout using defaultView.innerWidth.
		};

		defaultView.addEventListener( 'resize', onResize );

		return () => {
			defaultView.removeEventListener( 'resize', onResize );
		};
	}, [] );

	return <div { ...useBlockProps( { ref } ) }>…</div>;
}
```

- **Load canvas styles through `block.json`** (`editorStyle`, `style`) or the `enqueue_block_assets` hook. Styles enqueued with `admin_enqueue_scripts` load into the admin page outside the iframe and won't reach block content. Keep `enqueue_block_editor_assets` for editor UI (sidebars, panels, plugins), not for styling content.
- **Third-party libraries** that measure or query the DOM (sliders, maps, masonry) must be initialised against `ownerDocument`/`defaultView`, not the globals.

## Interactivity API

For blocks that need client-side interactivity without a full React app. Uses server-rendered HTML with declarative directives.

### render.php with Interactivity API

Use **context** (`data-wp-context`) for per-instance values so each block on the page has its own state. Global `state` is shared by every instance of the namespace — putting `isOpen` there would open and close every accordion at once.

```php
<?php
declare(strict_types=1);

// Unique per instance so multiple blocks on one page don't share an ID.
$content_id = wp_unique_id( 'plugin-name-accordion-' );
?>
<div
	<?php echo get_block_wrapper_attributes(); // phpcs:ignore WordPress.Security.EscapeOutput.OutputNotEscaped -- Escaped by core. ?>
	data-wp-interactive="plugin-name/accordion"
	<?php echo wp_interactivity_data_wp_context( [ 'isOpen' => false ] ); // phpcs:ignore WordPress.Security.EscapeOutput.OutputNotEscaped -- Escaped by core. ?>
>
	<button
		type="button"
		data-wp-on--click="actions.toggle"
		data-wp-bind--aria-expanded="context.isOpen"
		aria-expanded="false"
		aria-controls="<?php echo esc_attr( $content_id ); ?>"
	>
		<?php echo esc_html( $attributes['heading'] ?? __( 'Toggle', 'plugin-name' ) ); ?>
		<span data-wp-text="state.icon" aria-hidden="true">▼</span>
	</button>

	<div
		id="<?php echo esc_attr( $content_id ); ?>"
		data-wp-bind--hidden="!context.isOpen"
		data-wp-class--is-visible="context.isOpen"
		hidden
	>
		<?php echo wp_kses_post( $content ); ?>
	</div>
</div>
```

Directives take a **reference** to a value (`state.x`, `context.x`, `actions.x`, optionally negated with `!`) — never an expression. `data-wp-text="state.isOpen ? '▲' : '▼'"` does not work. Put any logic in a derived-state getter in the store (like `state.icon` below), and render the initial value server-side so there's no flash before hydration.

### view.js (Interactivity Store)

```js
import { store, getContext } from '@wordpress/interactivity';

store( 'plugin-name/accordion', {
	state: {
		// Derived state: computed per instance from the element's context.
		get icon() {
			return getContext().isOpen ? '▲' : '▼';
		},
	},
	actions: {
		toggle() {
			const context = getContext();
			context.isOpen = ! context.isOpen;
		},
	},
} );
```

Use `wp_interactivity_state()` in PHP only for values that are genuinely shared across every instance (e.g. a global cart count, translated strings, REST URLs).

### block.json additions for Interactivity API

Add these to block.json:

```json
{
    "supports": {
        "interactivity": true
    },
    "viewScriptModule": "file:./view.js"
}
```

Note: Use `viewScriptModule` (not `viewScript`) for Interactivity API blocks — it loads as an ES module.

### Common Directives

| Directive | Purpose |
|-----------|---------|
| `data-wp-interactive="namespace"` | Marks the interactive region |
| `data-wp-on--click="actions.fn"` | Event handler |
| `data-wp-bind--attr="state.val"` | Bind attribute to state |
| `data-wp-text="state.val"` | Set text content |
| `data-wp-class--name="state.bool"` | Toggle CSS class |
| `data-wp-bind--hidden="!state.bool"` | Show/hide element |
| `data-wp-context='{"key":"val"}'` | Local context for subtree |
| `data-wp-each="state.items"` | Loop over array |
| `data-wp-init="callbacks.onInit"` | Run on mount |
| `data-wp-watch="callbacks.onChange"` | React to state changes |

## Block Patterns

Register block patterns to provide pre-configured block combinations:

```php
add_action( 'init', static function (): void {
    register_block_pattern(
        'plugin-name/hero-section',
        [
            'title'       => __( 'Hero Section', 'plugin-name' ),
            'description' => __( 'A hero section with heading and CTA.', 'plugin-name' ),
            'categories'  => [ 'featured' ],
            'content'     => '<!-- wp:group {"align":"full","layout":{"type":"constrained"}} -->
                <div class="wp-block-group alignfull">
                    <!-- wp:heading {"level":1} -->
                    <h1 class="wp-block-heading">Your Heading Here</h1>
                    <!-- /wp:heading -->
                    <!-- wp:buttons -->
                    <div class="wp-block-buttons">
                        <!-- wp:button -->
                        <div class="wp-block-button"><a class="wp-block-button__link">Get Started</a></div>
                        <!-- /wp:button -->
                    </div>
                    <!-- /wp:buttons -->
                </div>
                <!-- /wp:group -->',
        ]
    );
} );
```

## Block Styles

Register visual variations for existing blocks:

```php
add_action( 'init', static function (): void {
    register_block_style( 'core/button', [
        'name'  => 'plugin-name-outline',
        'label' => __( 'Outline', 'plugin-name' ),
    ] );
} );
```
