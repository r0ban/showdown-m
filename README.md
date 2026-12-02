# Showdown Messages

Pokémon Showdown battles played one message at a time, in the style of GamePigeon.

**Play it here: https://r0ban.github.io/showdown-m/**

Showdown Messages runs Gen 9 Random Battles on the real Pokémon Showdown battle engine. You take your turn, copy the battle message, and paste it into any chat app (iMessage, WhatsApp, Discord…). Your friend pastes it into the app, watches what happened, takes their turn and sends one back.

It's a single HTML file with no build step and no server.

## Play

- **Send to a friend.** Each turn becomes a short text code that you paste into your chat.
- **Pass & play.** Two players on one device, with a cover screen between turns.
- **Practice vs CPU.** A simple computer opponent to play against.

Each player gets one random 6-Pokémon team with Showdown's Random Battle sets. Teams can't be rerolled, and the first Pokémon on each team leads automatically, so the game goes straight into the battle.

## Run it

- **Open the file:** open `index.html` in a browser. It needs an internet connection the first time to load the simulator from jsDelivr.
- **Host it on GitHub Pages:** in the repo, go to Settings → Pages, set the source to "Deploy from a branch", and pick `main` and `/ (root)`.

## Features

- **Battle engine:** the real Showdown engine, with abilities, items, Terastallization, weather, terrain, hazards, U-turn and forced switches.
- **Battle log:** a Showdown-style log written from your side of the battle. You see your own exact HP and your opponent's as a percentage.
- **Pokémon details:** tap any Pokémon to see its details.
  - Your own: ability, item, Tera type, moves with PP, and actual stats.
  - The opponent's: only what has been revealed so far, plus estimated stats.
- **Visuals:**
  - Type symbols.
  - Attack shots in the move's type colour, status-move rings, and switch-in and faint animations.
  - Backgrounds for rain, sun, sand, snow and wind, and platform glows for the four terrains.
  - Animations turn off when reduced motion is set on the device.

## How it works

Showdown battles are deterministic: the same seed and the same choices always produce the same battle. So a battle message carries only:

- the battle seed,
- both packed teams,
- the ordered list of choices made so far (for example `["p1","move 2 terastallize"]`),
- how far each player has watched the log.

Each device rebuilds the battle by replaying the choices through the simulator. The data is JSON, compressed with deflate-raw, lightly masked and base64url-encoded, with a `PSM2` prefix. A message is about 700–1,500 characters.

On each visit, a player:

1. watches the new part of the log,
2. makes every choice the simulator asks of them (forced switches, then a move),
3. sends the message once the battle is waiting only on the opponent.

See [`docs/design.md`](docs/design.md) for more detail.

## Known limitations

- **Hidden information isn't truly hidden.** A locked-in move and the opponent's team are only masked inside the message, not encrypted. Someone who decodes a message can read them. Fixing this would need a server or a commit-reveal scheme.
- **Both players need the same simulator version.** The versions are pinned to `@pkmn/sim@0.11.0` and `@pkmn/randoms@0.11.0`.
- **No official Pokémon artwork.** Pokémon are shown as type-coloured badges with the dex number.

## Credits

- [Pokémon Showdown](https://github.com/smogon/pokemon-showdown) by Smogon. MIT licence.
- [`@pkmn/sim`](https://github.com/pkmn/ps) and `@pkmn/randoms`, browser builds of the Showdown simulator and its Random Battle generator. MIT licence.
- Loaded from [jsDelivr](https://www.jsdelivr.com/).

## Disclaimer

This is a non-commercial fan project. Pokémon and Pokémon character names are trademarks of Nintendo, Creatures Inc. and GAME FREAK inc. This project is not affiliated with or endorsed by them or by Smogon.
