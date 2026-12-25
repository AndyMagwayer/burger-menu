# burger-menu

## Check nested menu placement at the right edge

On desktop [main.css](main.css) places nested dropdowns at `right-start` and sets `--ui-dropdown-flip: false`. After wiring the required library, test a deep submenu when the parent is near the right edge of the viewport: the CSS explicitly disables automatic flipping for that level. Inspect placement before changing arrow activation or menu labels.
