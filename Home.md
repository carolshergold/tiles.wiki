### Iteration 1 - a basic design for a Tileset
*Technologies used: HTML and CSS*

The key feature of Tiles is that each tile is built up of a number (3 or 4) of elements drawn from a pool of possible elements, and with a set of colours that are used across the elements.

I've come up with a simple design in CSS built as 3 layers, each in its own div:

- a background layer colouring the entire cell
- a square on top of the background layer
- a smaller square offset against the middle layer 

The colour palette is applied through CSS classes.

Each element can be independently hidden by applying a `matched` CSS class to the div, which applies `display: none` to the div.

It's similar in feel to the Tileset [New Haven](https://github.com/carolshergold/tiles/blob/main/docs/Tileset_New_Haven.png).

#### Limitations and next steps
At this stage, there are only 14 cells rather than the full 30. Each cell has been manually added to the HTML, and had its styles applied by hand.

The next step is to generate a full set of cells programatically. 

In order for the gameplay of Tiles to work, each element+style combo has to be paired so that matching can take place. Styles need to be randomised for each new game play, but in a way that ensures that the matching takes place.

Once the cells have been generated, they need to be rendered as HTML

I'm assuming that each rendered cell will represent an object of class Cell, and that the game play mechanics will take place within the objects and then be rendered into HTML from there.



