# Ingredient constants

Every ingredient in a recipe is described by exactly three numbers:

| Constant | Meaning |
|---|---|
| **Hue** | Where the ingredient points on the color wheel, in whole degrees. Colorless ingredients have none. |
| **Saturation per unit** | How hard one unit pushes toward that hue. |
| **Darkening per unit** | How much brightness one unit removes, independent of color. |

A dash means the ingredient has no hue at all. It contributes nothing to the direction or the strength of the color and only removes brightness.

**Pushes toward** is the ingredient's hue at full strength and brightness; the direction it pulls the pot, with its strength and darkening set aside. It may not be a color the ingredient can produce on its own.

**1 unit alone** is what a single unit actually makes, which is the cheapest way to check a constant against the game.

**Recipes** is how many single-ingredient recipes will achieve either black or full saturation.

## Sorted A–Z

| Ingredient | Hue | Saturation / unit | Darkening / unit | Pushes toward | 1 unit alone | Recipes |
|---|--:|--:|--:|---|---|--:|
| Acorn | — | — | 2 | — | `#f7f7f7` | 38 |
| Aridberry | 270° | 10 | 5 | `#8000ff` | `#e6daf2` | 20 |
| Basil | 111° | 10 | 5 | `#26ff00` | `#def2da` | 20 |
| Beet | 348° | 10 | 5 | `#ff0033` | `#f2dadf` | 20 |
| Bird of Paradise | 336° | 5 | — | `#ff0066` | `#fff2f7` | 20 |
| Black Nightshade Flower | — | — | 5 | — | `#f0f0f0` | 20 |
| Blackberry | — | — | 10 | — | `#e3e3e3` | 10 |
| Blueberry | 240° | 10 | — | `#0000ff` | `#e6e6ff` | 10 |
| Bluebonnet Flower | 230° | 5 | — | `#002bff` | `#f2f4ff` | 20 |
| Carrot | 27° | 10 | 5 | `#ff7300` | `#f2e5da` | 19 |
| Cineraria Flower | 210° | 5 | — | `#0080ff` | `#f2f9ff` | 20 |
| Cloudberry | 30° | 10 | 5 | `#ff8000` | `#f2e6da` | 20 |
| Coal | — | — | 20 | — | `#c9c9c9` | 5 |
| Cranberry | 7° | 10 | 5 | `#ff1e00` | `#f2ddda` | 19 |
| Crystal Flower | 190° | 10 | — | `#00d5ff` | `#e6fbff` | 10 |
| Dandelion | 55° | 5 | — | `#ffea00` | `#fffef2` | 20 |
| Desert Rose | 25° | 5 | — | `#ff6a00` | `#fff8f2` | 20 |
| Dragonblood Sap | 2° | 50 | 10 | `#ff0900` | `#e67773` | 9 |
| Fire Flower | 345° | 10 | — | `#ff0040` | `#ffe6ec` | 10 |
| Frangipanis Flower | 310° | 2 | — | `#ff00d5` | `#fffafe` | 36 |
| Gerbera Daisy | 43° | 5 | — | `#ffb700` | `#fffbf2` | 20 |
| Grape Bundle | 335° | 10 | 5 | `#ff006a` | `#f2dae4` | 20 |
| Hellebore Flower | 100° | 5 | — | `#55ff00` | `#f7fff2` | 20 |
| Iceberry | 180° | 10 | 5 | `#00ffff` | `#daf2f2` | 20 |
| Kelp | 106° | 10 | 5 | `#3cff00` | `#e0f2da` | 20 |
| Lemon | 60° | 10 | 5 | `#ffff00` | `#f2f2da` | 19 |
| Liatris Flower | 280° | 5 | — | `#aa00ff` | `#fbf2ff` | 20 |
| Lime | 80° | 10 | 5 | `#aaff00` | `#eaf2da` | 20 |
| Lotus Flower | 63° | 7 | — | `#f2ff00` | `#feffed` | 15 |
| Mango | 57° | 10 | 5 | `#fff200` | `#f2f1da` | 20 |
| Mint | 122° | 10 | 5 | `#00ff09` | `#daf2db` | 20 |
| Morel Mushroom | 41° | 3 | 2 | `#ffae00` | `#faf8f2` | 25 |
| Mulberry | 290° | 7 | 7 | `#d500ff` | `#eadded` | 15 |
| Mullein Flower | 47° | 5 | — | `#ffc800` | `#fffcf2` | 20 |
| Olive | 72° | 2 | 2 | `#ccff00` | `#f9faf5` | 50 |
| Oozeberry | 130° | 10 | 5 | `#00ff2b` | `#daf2de` | 19 |
| Orange | 33° | 10 | 5 | `#ff8c00` | `#f2e7da` | 20 |
| Pansy | 165° | 5 | — | `#00ffbf` | `#f2fffc` | 20 |
| Pimpernel Flower | 15° | 5 | — | `#ff4000` | `#fff5f2` | 20 |
| Pineapple | 52° | 10 | 5 | `#ffdd00` | `#f2efda` | 10 |
| Pink Zinnia | 320° | 5 | — | `#ff00aa` | `#fff2fb` | 20 |
| Plum | 285° | 10 | 5 | `#bf00ff` | `#ecdaf2` | 20 |
| Poppy | 38° | 5 | — | `#ffa200` | `#fffaf2` | 20 |
| Raspberry | 0° | 10 | — | `#ff0000` | `#ffe6e6` | 10 |
| Red Rose | 355° | 5 | — | `#ff0015` | `#fff2f3` | 20 |
| Saffron | 32° | 5 | — | `#ff8800` | `#fff9f2` | 2 |
| Seaberry | 65° | 10 | 5 | `#eaff00` | `#f0f2da` | 20 |
| Spiderwort Flower | 263° | 5 | — | `#6200ff` | `#f7f2ff` | 20 |
| Spinach | 115° | 10 | 10 | `#15ff00` | `#d0e6cf` | 4 |
| Star Flower | 200° | 5 | — | `#00aaff` | `#f2fbff` | 20 |
| Strawberry | 5° | 10 | 5 | `#ff1500` | `#f2dcda` | 19 |
| Sulfur | 51° | 5 | — | `#ffd900` | `#fffdf2` | 20 |
| Water Iris | 300° | 5 | — | `#ff00ff` | `#fff2ff` | 20 |

## Sorted by hue

Colourless ingredients are listed last.

| Ingredient | Hue | Saturation / unit | Darkening / unit | Pushes toward | 1 unit alone | Recipes |
|---|--:|--:|--:|---|---|--:|
| Raspberry | 0° | 10 | — | `#ff0000` | `#ffe6e6` | 10 |
| Dragonblood Sap | 2° | 50 | 10 | `#ff0900` | `#e67773` | 9 |
| Strawberry | 5° | 10 | 5 | `#ff1500` | `#f2dcda` | 19 |
| Cranberry | 7° | 10 | 5 | `#ff1e00` | `#f2ddda` | 19 |
| Pimpernel Flower | 15° | 5 | — | `#ff4000` | `#fff5f2` | 20 |
| Desert Rose | 25° | 5 | — | `#ff6a00` | `#fff8f2` | 20 |
| Carrot | 27° | 10 | 5 | `#ff7300` | `#f2e5da` | 19 |
| Cloudberry | 30° | 10 | 5 | `#ff8000` | `#f2e6da` | 20 |
| Saffron | 32° | 5 | — | `#ff8800` | `#fff9f2` | 2 |
| Orange | 33° | 10 | 5 | `#ff8c00` | `#f2e7da` | 20 |
| Poppy | 38° | 5 | — | `#ffa200` | `#fffaf2` | 20 |
| Morel Mushroom | 41° | 3 | 2 | `#ffae00` | `#faf8f2` | 25 |
| Gerbera Daisy | 43° | 5 | — | `#ffb700` | `#fffbf2` | 20 |
| Mullein Flower | 47° | 5 | — | `#ffc800` | `#fffcf2` | 20 |
| Sulfur | 51° | 5 | — | `#ffd900` | `#fffdf2` | 20 |
| Pineapple | 52° | 10 | 5 | `#ffdd00` | `#f2efda` | 10 |
| Dandelion | 55° | 5 | — | `#ffea00` | `#fffef2` | 20 |
| Mango | 57° | 10 | 5 | `#fff200` | `#f2f1da` | 20 |
| Lemon | 60° | 10 | 5 | `#ffff00` | `#f2f2da` | 19 |
| Lotus Flower | 63° | 7 | — | `#f2ff00` | `#feffed` | 15 |
| Seaberry | 65° | 10 | 5 | `#eaff00` | `#f0f2da` | 20 |
| Olive | 72° | 2 | 2 | `#ccff00` | `#f9faf5` | 50 |
| Lime | 80° | 10 | 5 | `#aaff00` | `#eaf2da` | 20 |
| Hellebore Flower | 100° | 5 | — | `#55ff00` | `#f7fff2` | 20 |
| Kelp | 106° | 10 | 5 | `#3cff00` | `#e0f2da` | 20 |
| Basil | 111° | 10 | 5 | `#26ff00` | `#def2da` | 20 |
| Spinach | 115° | 10 | 10 | `#15ff00` | `#d0e6cf` | 4 |
| Mint | 122° | 10 | 5 | `#00ff09` | `#daf2db` | 20 |
| Oozeberry | 130° | 10 | 5 | `#00ff2b` | `#daf2de` | 19 |
| Pansy | 165° | 5 | — | `#00ffbf` | `#f2fffc` | 20 |
| Iceberry | 180° | 10 | 5 | `#00ffff` | `#daf2f2` | 20 |
| Crystal Flower | 190° | 10 | — | `#00d5ff` | `#e6fbff` | 10 |
| Star Flower | 200° | 5 | — | `#00aaff` | `#f2fbff` | 20 |
| Cineraria Flower | 210° | 5 | — | `#0080ff` | `#f2f9ff` | 20 |
| Bluebonnet Flower | 230° | 5 | — | `#002bff` | `#f2f4ff` | 20 |
| Blueberry | 240° | 10 | — | `#0000ff` | `#e6e6ff` | 10 |
| Spiderwort Flower | 263° | 5 | — | `#6200ff` | `#f7f2ff` | 20 |
| Aridberry | 270° | 10 | 5 | `#8000ff` | `#e6daf2` | 20 |
| Liatris Flower | 280° | 5 | — | `#aa00ff` | `#fbf2ff` | 20 |
| Plum | 285° | 10 | 5 | `#bf00ff` | `#ecdaf2` | 20 |
| Mulberry | 290° | 7 | 7 | `#d500ff` | `#eadded` | 15 |
| Water Iris | 300° | 5 | — | `#ff00ff` | `#fff2ff` | 20 |
| Frangipanis Flower | 310° | 2 | — | `#ff00d5` | `#fffafe` | 36 |
| Pink Zinnia | 320° | 5 | — | `#ff00aa` | `#fff2fb` | 20 |
| Grape Bundle | 335° | 10 | 5 | `#ff006a` | `#f2dae4` | 20 |
| Bird of Paradise | 336° | 5 | — | `#ff0066` | `#fff2f7` | 20 |
| Fire Flower | 345° | 10 | — | `#ff0040` | `#ffe6ec` | 10 |
| Beet | 348° | 10 | 5 | `#ff0033` | `#f2dadf` | 20 |
| Red Rose | 355° | 5 | — | `#ff0015` | `#fff2f3` | 20 |
| Acorn | — | — | 2 | — | `#f7f7f7` | 38 |
| Black Nightshade Flower | — | — | 5 | — | `#f0f0f0` | 20 |
| Blackberry | — | — | 10 | — | `#e3e3e3` | 10 |
| Coal | — | — | 20 | — | `#c9c9c9` | 5 |