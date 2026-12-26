# burger-menu

Source files: [index.html](index.html).

## Prepare a navigation menu for actual destinations

The nested links in [index.html](index.html) use `href="#"`, including leaf categories. In [script.js](script.js) the desktop dropdown sets `itemClickHide: false`, so demo item activation is not a completed navigation flow. When adapting the markup, provide real routes for leaves and separately decide whether a successful leaf selection closes the menu; do not assume placeholder anchors test that behavior.
