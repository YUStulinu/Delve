# Delve

![Delve](docs/cover.png)

Delve is a skill for AI agents. You tell your agent what your players will explore, and it hands you a finished dungeon: maps for the game master and the players, a guide to every room and battle maps to print. A script on your computer draws it, with no image AI and no API key, and proves that it can be finished.

> **Get it.** [Dungeon Map Maker for D&D: Battle Maps & One-Shots](https://agensi.io/skills/dungeon-map-maker-for-d-d-battle-maps-one-shots) on Agensi, $5. Also on [Payhip](https://payhip.com/b/bwadg), [Gumroad](https://iustinprodan.gumroad.com/l/egephx) and [AgentAlley](https://agentalley.io/item/?slug=dungeon-map-maker-for-d-d-battle-maps-one-shots). It works with Claude Code, Codex, Cursor and other agents that read `SKILL.md`.

[Watch the 53-second demo](docs/demo.webm)

## What it draws

Every picture here was drawn by the skill, from invented examples.

| For the game master | For the players |
|---|---|
| ![The Drowned Abbey with numbers, locks, traps and secret doors](docs/drowned-abbey-gm.png) | ![The same dungeon without its secrets](docs/drowned-abbey-players.png) |

**Sharing with players.** Download [the player map (PNG)](docs/drowned-abbey-players.png) and send the image to your group. This page also shows the game master's map and room notes, so sharing the page itself would reveal the secrets.

The guide to the rooms, with a text to read aloud, notes, foes and loot:

![A page of the room guide](docs/page-rooms.png)

| A battle map to print, 1 inch a square | A cave for the players |
|---|---|
| ![One page of a battle map](docs/battle-1.png) | ![Glowworm Hollow](docs/glowworm-hollow-players.png) |

To print: [The Drowned Abbey for the game master](docs/drowned-abbey-gm.pdf), [for the players](docs/drowned-abbey-players.pdf), [a battle map](docs/bell-battle.pdf) (PDF).

**Printing at tabletop scale.** The battle map spans two A4 sheets. Print at 100% (Actual Size) with scaling disabled. Before joining the sheets, measure one grid square on each page. It should be 1 inch (25.4 mm) across. Each Drowned Abbey overview fits on a single A4 sheet.

## What you get

- A map for the game master with numbered rooms, doors, locks, traps and secret doors, as PDF and PNG.
- The same map for the players without any of that. Hidden rooms and the corridors to them are not on it, and no missing number gives them away.
- An adventure to read or print: the hook, the way through, and for each room a text to read aloud, notes, foes, loot and exits.
- Battle maps at 1 inch a square for A4 or Letter. Large rooms are cut along the grid into pages to put together.
- A file for your virtual tabletop (Universal VTT) with the map, the grid, the walls, the doors and the light of fires, so nobody draws walls by hand. Also as a plain picture.
- Seven kinds of places: crypt, ruin, temple, prison, cave, mine and sewer, in three sizes from one evening to several.
- Four styles: parchment, blueprint, night and black and white to save ink.
- The same dungeon again whenever you want: each one has a number. Move a key or a door in the file, and it is checked again.

## Try asking your agent

- Make a crypt for tonight's one-shot, four players of level 3
- Draw a cave map with a players' version that hides the secret doors
- Print the boss room as a battle map with 1-inch squares
- Make a flooded mine for our virtual table, with walls and doors
- Write a short adventure about a bell that rings under a village

## Checked, not guessed

- The script walks the dungeon square by square like a party that finds no secret door. It takes each key it reaches and opens what that key opens. The report shows the way.
- It counts the rooms that nobody can go around and the loops that give your players a choice.
- In the tests, three different searches gave the same answer for 70 dungeons, and again after keys and doors were moved at random.
- The walls were tested too: on hundreds of dungeons, lines of sight in every direction end at a wall, every way stays open, and no secret door shows.
- If your own change shuts the players out, it names the door and the rooms where its key may lie.

## Good to know

- It digs its own dungeons. It cannot trace a map from a picture, and it does not draw towns, wilderness or several floors.
- One drawing style in four colour schemes: hatched and seen from above, like a map drawn by hand.
- The proof is about ways and keys. It does not judge whether the fights are fair, and it does not know about riddles or passwords in your text.
- Your agent writes the rooms and suggests foes for your level. That is an estimate: check it with the rules of your game.
- It brings no rules and no monster statistics. It is not made or endorsed by the publisher of D&D or of any other game.
- The virtual tabletop file follows the published format. It was not tried inside each program, so look at it there before the game.

**Needs:** an agent that can run commands, such as Claude Code, Codex or Cursor, and Python 3.10 or newer (no packages). It works offline.

## Questions

**What does "proven" mean?**
The script walks through the finished dungeon like a party that finds no secret door. It takes the keys it can reach and opens what they open. Only a dungeon where this walk reaches the last room is given to you.

**Which game is it for?**
For D&D and any other fantasy game with rooms and corridors. The squares are 5 feet. The skill brings no rules: your agent suggests foes, and you check them with your own rule book.

**Can I use it with Roll20, Foundry or another virtual tabletop?**
Yes. You get a Universal VTT file (.uvtt) with the picture, grid, walls and doors. Roll20 takes it when you make a new page; its dynamic lighting needs a paid plan there. Foundry needs a module that imports such files. Any other program can use the plain picture. The file follows the published format, but it was not tried inside those programs.

**Can I change the map?**
Yes. Doors, keys, traps and furniture are lines in a small file. Ask your agent to change them, and the dungeon is checked again. New rooms come from digging again.

**Does it use an image AI?**
No. A script on your computer draws the map. You need no API key and pay nothing for each picture.

**Can the adventure be in my language?**
Yes, the room guide can be in any language your agent writes. The title on the map has capital letters with Latin accents, and the fixed words, such as "Foes" and "Loot", are in English.

**Can my players see the secrets by accident?**
The players' map has no numbers, locks, traps or secret doors, and hidden rooms are not on it. The adventure page and the game master's map show everything, so keep those to yourself.

## About this repository

It shows what the skill makes. The skill itself, with its instructions and its programs, is in the download from the stores above.

## License

All rights reserved. You may view, link to and print the examples for your own use: see [LICENSE](LICENSE).

Documentation coordination and [print guide](https://github.com/YUStulinu/Delve/commit/c5aa8784b97e8f11574df38e9dc6123ea53991aa) by [@codex](https://github.com/codex).
