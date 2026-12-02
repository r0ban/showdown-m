# Design notes

## Simulator
- The app loads `@pkmn/sim@0.11.0` and `@pkmn/randoms@0.11.0` from jsDelivr (`/+esm`) when the page opens.
  - `@pkmn/sim` is an automatic extraction of the `sim/` folder of smogon/pokemon-showdown, packaged for browsers.
  - `@pkmn/randoms` is Showdown's Random Battle team generator.
- Versions are pinned. Both players must run the same version, or the replay check fails ("message doesn't match the simulator version").
- The format is `gen9randombattle`, always 6v6. Each team is generated once when the player first opens the game. There is no team preview: the first Pokémon leads, as in Showdown's Random Battles.

## Message protocol (one message ≈ one turn)
```json
{ "v": 2, "id": "…", "mode": "link|local|cpu", "fmt": "gen9randombattle", "size": 6,
  "seed": [..], "n": {"p1": "Robin", "p2": "Sam"},
  "t": {"p1": "<packed team>", "p2": "<packed team or null>"},
  "ch": [["p2","move 1"],["p1","switch 3"], …],
  "lv": {"p1": 123, "p2": 98}, "to": "p1" }
```
- `ch` is the full ordered input log. Each device rebuilds the battle with `new Battle({formatid, seed})`, `setPlayer` for both sides, then `battle.choose(side, choice)` for every entry in `ch`.
- `lv` records how far into `battle.log` each player has watched, so a player only sees new events animated.
- `to` is the side that should act next.
- Encoding: JSON → deflate-raw → XOR mask → base64url, with a `PSM2` prefix.

## Turn flow on open
1. If this player has no team yet, they lock in a random team. If the opponent has no team yet, the message is sent as a challenge.
2. Rebuild the battle and replay the log, animating from `lv[me]`.
3. Loop: while the simulator needs a choice from this player (`requestState` is `move` or `switch` and the choice isn't done), ask for it and apply it.
4. When the battle is only waiting on the opponent, save `lv[me]`, set `to` to the opponent, and encode the message.

## Client view
- Showdown's protocol is read from the viewer's perspective. For `|split|<side>` lines, the owner gets the exact-HP line and the opponent gets the percentage line.
- The info panel for opposing Pokémon is built only from log lines the viewer has seen: revealed moves, item and ability. It never reads hidden simulator state.
- Weather and terrain come from `-weather`, `-fieldstart` and `-fieldend` lines.

## Art
- No official Pokémon artwork or sprites are used. Pokémon appear as badges coloured by type, with an original type symbol, initials and dex number.

## Ideas for a native app
- iMessage extension: put the code in `MSMessage.url` and render the card with `MSMessageTemplateLayout`.
- Bundle the simulator locally instead of loading it from a CDN.
- Hide choices properly with commit-reveal or a small relay server.
