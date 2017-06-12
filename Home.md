For all those people who have more curios than they know what to do with or people who just love to organize. These triggers will interpret all your curio pieces and organize them by collection and set, finally how many of each piece you have.

## Usage
Triggers off of `CURIOS PIECES`. It will hide all the pieces and auto-send `MORE` until every piece has been analysed. After that it will output the summary.

## CONs
- Doesn't know what pieces you are missing *if you only have one piece in the curio*

- Doesn't put the regular pieces “in order” (though, will always put the Rare at the front)

- Clicking "Missing?" will create and break apart a partial to find the missing pieces. This may cause ids on the curios pieces used to change.

## PROs
- Doesn't require you to update a database.

- Once you have all ten pieces you can build the curio with the click of a button.

- Quick access to the curio market when you view a specific curio.

## Features

- You can click on the Collection name or the Set name to search `CURIO LIST ALL <collection>` or `CURIO LIST ALL <set>` respectively.

- Lists how many of the curio pieces you have. If you have 0, it is a red dash. If you have one, it is a default grey one. If you have more than one of that curio, it displays the number in green. This is assuming you want to know which extras you can trade away.

- Placing your mouse over any curio piece will show a tooltip Description of the curio piece.

- Clicking on the curio piece searches for `CURIO LIST ALL <curio>` and `CURIOMARKET SHOW BUY <curio>` to view the ids of this curio along with who happens to be buying at the moment.

- Once you have all ten pieces the Organizer will show “Build Me!” in yellow text. You can click that to build the curio in one instant.

- If you have more than just one piece of a curio but not enough to complete the curio, you can click "Missing?". This command will quickly piece together the largest partial it can manage, examine it, display a summary, and break the partial back up. **This may change the id numbers of the curios used.**

- Viewing the "Missing?" will give you an option to "Buy" curios you don't have. "Buy" will send `CURIOMARKET SHOW SELL <curio>`.

## Possible Complications
- If you happen to have over 99 of one curio piece, it will show “#” instead of the number. The tooltip and search will still work.

- If Estaara comes out with a regular curio piece with the description that is just “Rare”, the code will toss the piece in with the Rares.

- The curio pieces are distinguished by their Descriptions in `CURIO LIST PIECES`. If these descriptions are ever non-unique, the Organizer will toss them under one label.

- Just in case the number of characters between Set and Collection or Collection and Description are not 21 and 13 respectively on your mudlet, you can change those numbers inside Curio Organizer Start.