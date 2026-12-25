# soccer-for-commentators

A live match board for football commentators, in Hebrew (right to left).

- `match-board/index.html`: the whole board in one file. 11 v 11 pitch, benches, right-click menu for goals, assists, cards and substitutions, timeline, player cards, coaches, referees and team info. It is published as a Claude artifact and stores matches in the artifact's database (`window.claude`), so opened directly from disk it shows no match and does not save to the board.
- `match-board/data/`: a snapshot of one match, Hapoel Rishon LeZion v Hapoel Petah Tikva, State Cup, 25.12.2026. `rishon-pt.json` is the match, `home.json` and `away.json` are the squads.
