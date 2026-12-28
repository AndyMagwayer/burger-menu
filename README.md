# burger-menu

Source: [index.html](index.html).

## Keep mobile tab selection distinct from desktop dropdown activation

[script.js](script.js) initializes Tablist for `.nav-submenu, .nav-menu`, while Dropdown is initialized only for `.nav-submenu`. The breakpoint options disable the Tablist from 1024px on and enable Dropdown there. When adding a nested menu, inspect whether it participates in both intended component queries and test the desktop and mobile paths independently rather than binding additional click handlers to every anchor.
