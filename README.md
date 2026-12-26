# chess-app-data

Opening books for the chess app. The app downloads the built-in book from here; the small
starter book is put into the app's installer. The app's source code is not here.

## Built-in opening book

Releases named `book-<date>` contain:

- `builtin-book.sqlite.zst`: an opening book (SQLite, zstd-compressed) with move
  statistics: for each position in the first 30 moves of each game, which moves
  were played, how often, how those games ended, and the players' average rating.
- `builtin-book.json`: version, size and SHA-256 checksum of the book, which the
  app uses to download and verify it.
- `LICENSE.md`: the license and credit for the book.

The book is made from the [Lichess broadcast games](https://database.lichess.org/#broadcasts)
(official broadcasts of over-the-board and online events). Engine games, unfinished
games, duplicates, games from custom positions and moves played in only one game
are left out; the games themselves are not included, only the statistics.

## Starter opening book

Releases named `starter-<date>` contain `starter-book.sqlite.zst`: a small opening book of
online games between strong players, from the
[Lichess game database](https://database.lichess.org/#standard_games) (rated games, blitz or
slower, no engines, both players rated 2500 or higher on Lichess).

## How the books are built

The workflows in this repository build the books on GitHub's computers when they are started by
hand. They use a ready-made program from the release named `program-<date>`; the licenses of the
open-source libraries in it are in the same release.

## License

- Built-in opening book: [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/),
  like the Lichess broadcast games it is derived from.
- Starter opening book: [Creative Commons CC0 1.0 (public domain)](https://creativecommons.org/publicdomain/zero/1.0/),
  like the Lichess game database it is made from.

See [LICENSE.md](LICENSE.md).
