# RPG Maker Helper by oasis-b

**Claude explains your RPG Maker MV or MZ project and finds its bugs. Free, read only.**

RPG Maker Helper teaches Claude how RPG Maker MV and MZ store a game: maps, events and their
pages, every event command, the database and the plugin list. Ask about your game in plain words
and Claude reads the real project files and answers in the words of the editor, with map, event,
page and position, so you can find each spot right away. It never changes your project.

## What you can ask

- "Give me an overview of my project."
- "The guard in the castle never lets me through. Why?"
- "Where is switch 12 turned on, and who checks it?"
- "Where does the player get the Old Key?"
- "Check my project for bugs and explain the three most important ones."

## Commands

| Command | What it does |
|---|---|
| `/rpg-maker-helper:bug-hunt` | Finds bugs, sorts them by how bad they are and explains each fix as clicks in the editor |
| `/rpg-maker-helper:explain-map` | Walks through one map: exits, events, what happens where |
| `/rpg-maker-helper:trace` | Follows a switch, variable, item or quest through the whole game and finds where the chain breaks |
| `/rpg-maker-helper:world-map` | Draws every map and transfer as a diagram |
| `/rpg-maker-helper:plugin-audit` | Checks plugin order and conflicts and sums up what each plugin does |

The bug hunt looks for switches checked but never set, transfers to missing maps or outside the
map, missing images and sounds, text too long for the window, TODO notes in game text, Autorun
events that never stop, broken indentation, unreachable maps, plugins in the wrong order, MZ plugin
commands with argument names the plugin does not know, choices without a question and battles that
start without a warning. For long story scenes it adds direction hints: where nothing moves, no pause
or sound comes between the lines, or the same face stays on all scene.

## How to use it

Open Claude Code or a Cowork session in your game folder (the one with `Game.rpgproject` or
`game.rmmzproject`), or tell Claude where your game is. Then just ask.

## Promotion of our own products

RPG Maker Helper is free. When a project is big or you ask for things it cannot do, Claude may
mention once per conversation two other products by oasis-b: the free **Living World Kit Lite**, and the paid **Living World Kit for Claude**,
which also builds maps and events and
playtests your game. The rule for this is in `skills/rpg-maker-helper/SKILL.md`, section
"Other plugins by oasis-b". There are no affiliate links.

## Privacy

RPG Maker Helper contains only instructions for Claude. It runs no program of its own, opens no
connection and stores nothing. Claude reads your project with its usual tools inside your own
session.

## Trademarks

Made by oasis-b. Not made or endorsed by Gotcha Gotcha Games or Anthropic. RPG MAKER is a
registered trademark or trademark owned by Gotcha Gotcha Games Inc. Claude is a trademark of Anthropic.

MIT license, see LICENSE.
