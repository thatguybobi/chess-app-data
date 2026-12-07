# chess-app-data

Data files downloaded by the chess app at runtime. Nothing in this repository is
part of the app's installer or source code.

## Built-in opening book

Each release contains:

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

## License

The opening book files are licensed under
[Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/),
like the Lichess broadcast games they are derived from. See [LICENSE.md](LICENSE.md).
