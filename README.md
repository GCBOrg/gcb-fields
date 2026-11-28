# @wordpress-gcb/fields

The field controls from [Gutenberg Control Blocks](https://gutenbergcontrolblocks.com) (GCB), as a package of their own.

GCB is a paid WordPress plugin for developers and agencies: you build a custom Gutenberg block from three plain files (`block.json`, `block.fields.json` and `render.php`), with no React to write, no build step and nothing to register. This package is the part of it that draws a block's fields in the editor. It is open source (GPL-2.0-or-later). **It is not the plugin**, and you don't need it to build blocks with GCB: the plugin already includes it.

Use this package when you want GCB's typed fields somewhere else: your own block's inspector, a meta box, or a headless editor. It gives you the control components, a renderer that turns the `controls` array from a `block.fields.json` into a settings panel, and the conditional-logic and validation helpers. What the controls need from the host (design tokens, a media picker and so on) is passed in, so nothing here depends on the plugin.

- Building blocks with GCB: [how to build a block](https://gutenbergcontrolblocks.com/guides/how-to-build-a-block/), [the docs](https://github.com/GCBOrg/gcb-docs) and [example blocks](https://github.com/GCBOrg/gcb-examples).
- Every field type and what it stores: [the field reference](https://gutenbergcontrolblocks.com/docs/fields/).

## Install

```bash
npm install @wordpress-gcb/fields
```

`@wordpress/*` are peer dependencies — provided by the WordPress editor runtime
(or your build's externals). `@dnd-kit/*` and `@tiptap/*` ship bundled.

## Usage

```jsx
import { GcbFieldsProvider, renderInspector } from '@wordpress-gcb/fields';

// controls = the `controls` array from a block.fields.json
<GcbFieldsProvider value={{ tokens, googleMapsEnabled: true }}>
  {renderInspector(controls, attributes, setAttributes)}
</GcbFieldsProvider>
```

The controls' styles are a stylesheet of their own; import it once, and a
`wp-scripts` build emits it beside the script (`build/index.css`) for the
editor:

```js
import '@wordpress-gcb/fields/style.css';
```

Each control receives `{ control, value, onChange, attributes }`. The provider
supplies what the controls need from the host:

| Inject | For |
| --- | --- |
| `tokens` | token-aware controls (select, range, spacing) |
| `googleMapsEnabled` | the google-map control |
| `media` | media picker adapter (image / gallery / file / richtext) |
| `apiFetch` | reference controls — calls core `wp/v2` (optional; defaults to `@wordpress/api-fetch`) |
| `variant` | `'sidebar'` (popovers) vs `'metabox'` (modals) |

All are optional; with none provided the package falls back to the WordPress
editor globals.

## Exports

- `renderInspector(controls, attributes, setAttributes, options?)`
- `controlComponents` — the control registry (`type` → component)
- `GcbFieldsProvider`, `useGcbFieldsConfig`
- `shouldRender`, `panelsContainingErrors`, `STRUCTURAL_TYPES`
- `ValidationContext`, `ControlContext`
- token helpers: `useTokens`, `getTokensByGroup`, `getAllTokenGroups`
- `@wordpress-gcb/fields/style.css` — the controls' styles (every rule starts with a control's own class)

## Links

- **Website:** <https://gutenbergcontrolblocks.com>
- **Docs:** <https://github.com/GCBOrg/gcb-docs>
- **Example blocks:** <https://github.com/GCBOrg/gcb-examples>
- **Source:** <https://github.com/GCBOrg/gcb-fields>
- **Issues:** <https://github.com/GCBOrg/gcb-fields/issues>

## License

GPL-2.0-or-later
