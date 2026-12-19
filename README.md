# burger-menu

## Use the dialog ID as the wiring anchor

In [index.html](index.html), the opener’s `data-ui-toggle="mob-nav"` targets the panel with `id="mob-nav"`. Its dismiss button and backdrop/content hooks have separate attributes. When reusing the markup with the dialog library wired up, update the panel ID and toggle target together, and keep the dialog hooks when restyling the child elements.
