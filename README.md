# burger-menu

Source: [index.html](index.html).

## Keep mobile panel height and padding in the same box model

[main.css](main.css) gives `.mob-nav-content` `height: 100%` plus 1.5rem vertical padding, without an explicit border-box rule for that panel. When adapting the drawer, check whether its outer height extends beyond the fixed viewport and whether the final menu item can be reached. Set a suitable sizing model and verify the intended scroll container after dependency wiring.
