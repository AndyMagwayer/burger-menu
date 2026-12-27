# burger-menu

Source: [index.html](index.html).

## Keep dropdown triggers adjacent to their lists

[script.js](script.js) finds a desktop dropdown's trigger using `submenu.previousElementSibling`. In [index.html](index.html) the parent anchor precedes the nested `ul.nav-submenu`. When adding an icon, helper or wrapper to the list item, put it inside the anchor rather than between anchor and the submenu; otherwise initialization may bind to the wrong element.
