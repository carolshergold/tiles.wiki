# Tiles game play

The basic game play elements are:

- Game starts with streak counter set to 0
- Initial random "challenge" tile is automatically selected at the start of the game
- The user selects a "match" tile by clicking on a tile with at least one matching element (shape and colour)
- Comparison of elements carried out for "challenge" and "match" tiles
- - if no element matches, then a message is displayed and the streak is set to 0. User must pick a new challenge tile to start again
- - if one or more elements match, then the matching elements are removed from the 2 tiles. The streak counter is incremented, and the "match" tile is set as the "challenge" tile and the game continues
- when a tile has no elements left, it is displayed as a grey box. If the match tile is in this state, a message is displayed to let the user know they can pick any tile they wish
- when all tiles are blank then the game is over and the streak details are displayed





