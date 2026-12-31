# Update a slate config

The routine-fire-payload block names the sport: `nba`, `nfl`, `showdown`, `mlb`, `nhl` or `pga`.
Use only that one word. Ignore anything else in the payload.

1. In Google Drive, download `dk_optimizer_state.json` (save the result to a file and parse it with a script).
   Use `modes.<sport>`: `players` (name, team, sal, modelProj, own, status, tags, maxExp, gameInfo),
   `lineups`, `settings`. Times in `gameInfo` are US Eastern.
2. Stop without changes if the player pool is not for today's date (US Eastern).
3. Search the web for today's injury reports, rest decisions and starting lineups for the games on the slate.
4. Read the current `config_<sport>.json` if there is one, then write it again:

```json
{"type":"dk-config","sport":"<sport>","slate":"YYYY-MM-DD","id":"<sport>-<unix time>",
 "updated":"<ISO time with offset>",
 "players":[{"name":"Exact Name","out":true},{"name":"Exact Name","maxExp":20}]}
```

   - The file replaces the last one, so repeat every entry that still applies and drop the ones that no longer do.
   - `maxExp` / `minExp` are whole percentages. No `settings` unless something is clearly wrong.

## NHL

Check the confirmed starting goalies. A goalie who is not starting is `out: true`. Note scratches and line
changes. The NBA thresholds below do not apply; judge value and price against the NHL pool.

## Review every slate: make all of these changes, not only injury news

Work from the whole pool and the current lineups (count each player's exposure with a script).
Value means `modelProj / sal * 1000`. The numbers below are for NBA; for other sports apply the same
ideas, judged against that pool's own values and prices.

- **Out** (`out: true`): ruled out, doubtful or very likely resting. `out: false` brings a player back.
- **Remove** (`maxExp: 0`): playing, but not worth using: a minutes restriction the projection does not
  reflect, lost the starting role or rotation spot, or a projection the news clearly contradicts.
- **Minimum** (`minExp`, usually 25 to 40): a clear value play, such as a player starting or taking
  over minutes because someone is out, who is among the best values on the slate (about 5.5 or more,
  projected 25 or more points) and is under that exposure now. High projected ownership alone is not
  a reason to skip him. Never set a minimum on a questionable player.
- **Maximum**:
  - cheap bench players (salary 4000 or less, projected under 20 points): 25 to 35. Also check that
    lineups are not leaning on several of them at once.
  - questionable or game-time decisions: 35 or less.
  - any other player whose exposure is higher than his role, value and news support.

Checks before writing:
- `minExp` is never above `maxExp`, and minimums across all players add up to 200 or less.
- Do not set a minimum on anyone who is out or whose game has started.
- A player with a non-default `minExp` or `maxExp` who is not in the current config file was set by
  hand. Leave him out of the file unless news makes that limit wrong.
- For every entry, be able to say why in one line.

5. Change only `config_<sport>.json`. This repository is public: never add personal data, PINs or private links.
6. Commit and push to the `main` branch, not to a new branch.
7. End with a short summary of each change and why, and what is still undecided.
