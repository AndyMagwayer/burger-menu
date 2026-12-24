# burger-menu

## Nested dropdown direction

[script.js](script.js) chooses `arrowActivation: "x"` for a submenu whose parent is inside another `.nav-submenu`; otherwise it uses `"y"`. When wiring the Jolty dependency and reorganizing nested menus, retain this structural distinction and test keyboard arrow navigation at both nesting levels rather than using the same direction for every menu.
