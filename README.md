# Mobile navigation: dependency notes

[index.html](index.html) contains the mobile dialog and desktop navigation markup. The behavior in [script.js](script.js) references Jolty's Dialog, Dropdown and Tablist; the checked-in page does not import Jolty. The script also starts with a copied playground header line rather than valid JavaScript.

This checkout shows the markup and styles in [main.css](main.css), but the mobile dialog and desktop dropdowns should not be treated as a working standalone demo. If the layout renders but opening the menu does nothing, start with the console and the dependency wiring.
