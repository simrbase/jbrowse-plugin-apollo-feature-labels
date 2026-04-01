# jbrowse-plugin-apollo-feature-labels

A JBrowse 2 plugin that draws feature name labels below gene glyphs on the [Apollo](https://github.com/GMOD/Apollo3) annotation track.

![Feature labels on Apollo annotation track](apollo-gene-label.png)

Apollo's built-in gene glyph does not display feature names on the track. This plugin adds a canvas overlay that reads the `Name` attribute from each top-level feature and renders it as text just below the feature row, updating reactively as you pan and zoom.

## Features

- Draws feature names below each top-level feature glyph on the Apollo annotation track
- Reads the `gff_name` attribute first, then falls back to `Name` (handles both GFF3-imported and manually created annotations)
- Labels only appear when the feature is wide enough on screen (≥ 20px) — no cluttered text at high zoom-out
- Text is clipped to the feature width so it never overlaps neighboring features
- Fully reactive via MobX — updates instantly as you navigate or as Apollo pushes annotation changes
- Non-interactive canvas overlay — does not interfere with clicking or selecting features

## Usage

Once installed, feature name labels appear automatically on the Apollo annotation track. No configuration required.

Labels are drawn for features that have either:
- A `gff_name` attribute (set by GFF3 import via Apollo's `Name=` field)
- A `Name` attribute (set when creating annotations manually in the Apollo UI)

## Deployment

Use `apollo-add-plugin` from [apollo-tools](https://github.com/your-org/apollo-tools):

```bash
apollo-add-plugin /path/to/jbrowse-plugin-apollo-feature-labels -i <instance>
```

Or manually build and register:

```bash
npm install
npm run build
# copy dist/jbrowse-plugin-apollo-feature-labels.umd.production.min.js to your JBrowse web directory
```

```json
{
  "plugins": [
    {
      "name": "ApolloFeatureLabels",
      "umdLoc": {
        "uri": "jbrowse-plugin-apollo-feature-labels.js"
      }
    }
  ]
}
```

## Development

Requires Node.js ≥ 18.

```bash
npm install       # install deps
npm run build     # production build → dist/
npm start         # dev server with watch
```

## How It Works

The plugin uses JBrowse2's `Core-extendPluggableElement` extension point to wrap the `LinearApolloDisplay` React component. A `GeneLabelsOverlay` canvas component is rendered on top of the Apollo track using absolute positioning and `pointer-events: none`.

Inside the overlay, a MobX `autorun` reacts to changes in `featureLayouts`, `featuresHeight`, and the linear genome view's pan/zoom state. For each top-level feature (row index 0) in the layout, it reads the feature's `gff_name` or `Name` attribute and draws the text on the canvas just below the feature row using `ctx.fillText()` with `maxWidth` clipping.

## License

MIT
