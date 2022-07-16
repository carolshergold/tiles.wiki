
### Component 1 - game play

- The basic game play elements are:
- - initial random "challenge" tile is automatically selected at the start of the game
- - the user selects a "match" tile by clicking on it
- - comparison of elements for "challenge" and "match" tiles
- - if no element matches, then a message is displayed and the streak is set to 0. User must pick a new challenge tile to start again
- - if one or more elements match, then the matching elements are removed from the 2 tiles. The streak counter is incremented, and the "match" tile is set as the "challenge" tile and the game continues
- - when a tile has no elements left, it is displayed as a grey box. If the match tile is in this state, a message is displayed to let the user know they can pick any tile they wish
- - when all tiles are blank then the game is over and the streak details are displayed

### Component 2 - CSS styling of UI

### Component 3 - Generating tile elements

I'm *assuming* that the tile elements are being created algorithmically using some kind of generative logic so that they will look different each day. I have only played the game on a few days, so have not built up a clear idea of the variety of visual variations.

My first thought about how to do this using pure CSS images. Cell components would be defined in a class. The style for the components could then be varied by passing in parameters to the class. The matching could then be handled by comparing the classes of the cells. When elements matched, the matching classes would be removed.

The colour palette could also be applied through CSS classes, and varied algorithmically again.



