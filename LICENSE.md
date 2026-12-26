# License of the data files

## Built-in opening book

The opening book files published in this repository's releases
(`builtin-book.sqlite.zst` and `builtin-book.json`) are licensed under the
**Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)**:
https://creativecommons.org/licenses/by-sa/4.0/

### Credit

Derived from the Lichess broadcast games database (https://database.lichess.org/),
by lichess.org and its contributors, licensed under CC BY-SA 4.0.

### Changes

The games were converted into opening statistics: for each position in the first
60 half-moves, the moves played, the number of games, the results (white wins /
draws / black wins) and the players' average rating. Engine (BOT) games, unfinished
games, duplicate games, games from custom start positions and moves played in fewer
than two games were left out. The individual games are not included.

You may share and adapt these files, including commercially, as long as you give
credit and share your adaptations under the same license.

## Starter opening book

`starter-book.sqlite.zst` is made from the Lichess game database (https://database.lichess.org/),
which lichess.org has dedicated to the public domain under Creative Commons CC0 1.0. The book is
dedicated to the public domain under the same terms:
https://creativecommons.org/publicdomain/zero/1.0/
