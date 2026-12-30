# Update a slate config

The routine-fire-payload block names the sport: `nba`, `nfl`, `showdown`, `mlb` or `pga`.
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

   - `out: true` only for players ruled out, doubtful or very likely resting. `out: false` brings one back.
   - `maxExp` / `minExp` are percentages. Cap risky or over-concentrated plays. Keep changes small.
   - The file replaces the last one, so repeat every entry that still applies.
   - No `settings` unless something is clearly wrong.
5. Change only `config_<sport>.json`. This repository is public: never add personal data, PINs or private links.
6. Commit and push to the `main` branch, not to a new branch.
7. End with a short summary of what changed and what is still undecided.
