# Searching the project and finding bugs

## Every place a command appears

Events live in three places: map events (`data/MapXXX.json`, `events[].pages[].list`), common events
(`data/CommonEvents.json`, `[].list`) and troop pages (`data/Troops.json`, `[].pages[].list`).
A search is only complete when it covered all three.

Read the files with your normal file tools and look at every command in every list. On a big
project, search the files in `data/` for the command code first (each command is stored as
`"code":121` and so on) and then read the events around each hit. Never write into the project
folder.

What to look for, by question. "First parameter" means the first value in the command's
parameter list, "second parameter" the next one.

| Question | Commands to look for |
|---|---|
| Where is switch S turned on or off | code 121 whose first and second parameter form a range that contains S |
| Where is switch S checked in a branch | code 111 with first parameter 0 and second parameter S |
| Where is variable V changed | code 122 whose first and second parameter form a range that contains V; also codes 103, 104 and 285 with first parameter V |
| Where is variable V checked | code 111 with first parameter 1 and second parameter V |
| Where is item I given or taken | code 126 with first parameter I (weapons 127, armors 128) |
| Where is item I checked | code 111 with first parameter 8 and second parameter I (weapon type 9, armor type 10) |
| Where is item I sold | codes 302 and 605 with first parameter 0 and second parameter I |
| Every transfer | code 201 |
| A text in messages and choices | codes 401, 102 and 402 whose parameters contain the text |
| Common event N called | code 117 with first parameter N |
| Plugin commands | codes 356 and 357 |

Page conditions are not commands: also check `pages[].conditions` (`switch1Id`, `switch2Id`,
`variableId`, `itemId`, `actorId`) and common events' `switchId`. Enemies drop items through
`Enemies.json` `dropItems: [{kind 1 item / 2 weapon / 3 armor, dataId, denominator}]`.

## Why does X not happen

1. Find the event that should do it (search its text or name).
2. List its pages with their conditions and trigger. Which page is active right now? Remember: the
   highest page whose conditions are all met.
3. For each condition, find where it gets set. Is that place reachable for the player, and does it
   set the same number?
4. Inside the page, follow the branches: which Conditional Branch blocks the way?
5. Check the trigger: Action Button needs the player to face the event and press OK; Player Touch
   needs "Same as characters" or the player must step on it; Autorun without a switch or self switch
   that turns it off freezes the game.

## Bug checks

Go through these when asked to find bugs. Report only what you confirmed by reading the event.

| Bug | How to find it |
|---|---|
| Switch checked but never set | Switch ids in page conditions and type-0 branches that no 121 covers (a plugin or script may set it: check script commands 355 and 655 and plugin parameters) |
| Variable checked but never changed | Same for variables with 122, 103, 104, 285 |
| Transfer to a missing map | 201 direct with a map id that has no `MapXXX.json` |
| Transfer outside the map or onto an event | target x,y outside width/height, or another event with "Same as characters" stands there |
| Missing image | `characterName` of pages, faces in 101, pictures in 231, enemy `battlerName` not found in `img/` |
| Missing sound | names in 241, 245, 249, 250 and map `bgm` not found in `audio/` |
| Text too long | more than 4 lines per Show Text window, or long lines (roughly 50 characters without a face, 40 with one in MV/MZ default size) |
| Lonely last word | a window whose last line holds a single word |
| TODO left in text | `TODO`, `FIXME`, `XXX` in 401, 402, 405 |
| Autorun that never stops | page with trigger 3 whose list never changes a switch, self switch or erases the event, and has no switch condition |
| Broken indentation | `indent` jumps by more than 1, or 411/412/404/413 at a different indent than their opener |
| Unreachable map | a map no 201 leads to and that is not the start map |
| Enemy without image | `Enemies.json` entry used in a troop with an empty `battlerName` |
| Plugin order | an MZ plugin's `@base` or `@orderAfter` plugin is missing or loads after it in `plugins.js`; a plugin with `status: false` that others need |
| Missing plugin file | a name in `plugins.js` without `js/plugins/<name>.js` |
| Plugin command that does nothing (MZ) | a 357 whose command name or argument names are not in that plugin's own `@command` and `@arg` list: MZ ignores it without a message |
| Choice without a question | a 102 Show Choices with no Show Text right before it, so the player sees options without knowing what is asked |
| Battle without a warning | a 301 Battle Processing in a story event with no line, sound or screen effect right before it |
| Item checked but never given | item ids in page conditions and type-8 branches that no 126, shop (302, 605), troop or enemy drop gives: a door or quest that waits for it never opens |
| Doubled word | the same word twice in a row in a 401 or 405 line, across a line break too |
| Name spelled two ways | a speaker name (MZ: 101 fourth parameter, MV: a first line like "Name:") that also appears with a different spelling, capital letter or accent |
| Description that does not match | an item or skill `description` with a number (heals 50 HP, 20% faster) that differs from its effect, damage formula or trait value |
| Speaker who is not there | a 101 with the face or name of an actor who left the party by 129 earlier on the way there and was not added back |
| Chapter reachable too early | a transfer into a later area whose event has no switch, variable or item condition while the story switches for it are only set afterwards |
| Shop with nothing new | a 302 shop whose goods are all sold by a shop the player reaches earlier |

## Scene direction

Long story scenes feel flat when nothing moves between the lines. These are hints, not bugs: report
them in their own group, after the bugs, and only for scenes with 8 or more Show Text windows.

| Hint | How to find it |
|---|---|
| Nobody moves | no 205 Set Movement Route, turn or 213 Show Balloon for more than two windows in a row |
| No breathing room | no 230 Wait for more than three windows in a row, above all right after someone walks |
| Wall of text | more than four Show Text windows in a row with no other command between them |
| Same face all scene | a speaker whose 101 face index never changes in a long, emotional scene |
| Silent scene | no 241, 245, 249 or 250 anywhere in a long scene |
| Cold start | the first command of the scene is a Show Text, before any move, sound or fade |

## Map as text

To show a map: read `width`, `height` and the events, then draw a grid with `.` for floor, the
event's first letter at its x,y, and mark transfers. Passability needs the tileset flags
(`Tilesets.json` `flags`, the lowest four bits block directions), so only claim a wall when you checked it.
