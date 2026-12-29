# burger-menu

Source: [index.html](index.html).

## Restore the close-icon aspect ratio declaration

[main.css](main.css) spells the close SVG's `aspect-ratio` property as `apsect-ratio` inside its mobile breakpoint. The malformed declaration is ignored. Check the computed aspect ratio when replacing the SVG, and retain equal visual dimensions for the cross icon after correcting the property in a future source revision.
