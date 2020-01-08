| Name | Definition | Example |
|---|---|---|
| Entity | | Player, Mob, Object or Item |
| Content | A gameplay experience made of combined core mechanics ||
| Server core | Library with shared server functionality ||
| Core mechanics | A low-level game interaction ||
| Deob | Short for de[obfuscation](https://en.wikipedia.org/wiki/Obfuscation_(software)). Generally referring to a reversed engineered game client. ||

## Client
| Updating | The method of transmitting player and non-player character information to the client. [In-depth reading](https://patents.google.com/patent/EP2425602B1/en) ||
| GPI | The method of updating players. Speculated to stand for Global Player Indexing. ||
| GNP | The method of updating non-player characters. Speculated to stand for Global NPC Positions. ||

## Content

## Technical
| Name | Definition | Example |
|---|---|---|
| Step | Movement from one `Position` to another. | Walking from Edgeville to Varrock will take 143 steps. |
| Event | See [Artemis odb contrib](https://github.com/DaanVanYperen/artemis-odb-contrib/wiki/EventBasics) | |
| Activity | Unused - something being done, no immediate goal | |
| Action | Unused - something with an aim or goal | |
| Task | A suspendable process | |
| Job | Paid task | |

### UI

| Name | Definition | Example |
|---|---|---|
| Window | An in-game interface for viewing information. A window is an array of `Widget`'s. Also known as an `Interface`. | Login screen, Lobby menu, Chat, Minimap, Inventory |
| Widget | A component of a `Window` that enables a user to perform a function. Also known as a `Component` | <ul><li>Window</li><li>Rectangle</li><li>Text</li><li>Sprite</li><li>Model</li><li>Button</li><li>Tooltip</li></ul> |
| Gameframe | The main in-game `Window` which holds the `Minimap`, `Control Panel`, `Chatbox` and other in-game windows. ||
| Control Panel | The `Window` which surrounds the inventory of the player. Also known as `Tabs` or `Ribbon`. ||
| Tooltip | Message shown when cursor is positioned over another `widget` | Stats menu "Current Xp:" |
| Model | Representation of a physical body using a collection of points in 3D space | The player (Head, Body, Legs), all items, objects, some `Window` backgrounds. |
| Sprite | A computer graphic | The login button is made up of 3 sprites: normal, hover and select. |
| Developer Console | Interface for entering commands, opened by pressing the ` key | |
| Fullscreen Window | A `Window` which takes up the entire game screen. | World Map, Login, Lobby |
| Main Window | A `Window` shown in the centre of the game screen. | Items Kept on Death, Price-Checker, Graphics Options |
| Background Window | A `Window` shown behind the `Main Window` | Black background or Fade to black |
| Overlay Window | A `Window` which sits on top of the game screen without interfering with game-play. | Godwars kill count, Vinesweeper points, Soul Wars scoreboard |
| Chatbox | A `Window` shown on top of the Chat window. | Milestone, Dialogue, Destroy Item, Item Search |
| Menu | A `Window` shown on the `Control Panel` | Combat Styles, Quest Journal, Inventory, Magic Spellbook, Friends List, Notes |
| Context Menu | The menu of options displayed when right-clicking on the game screen. | |


## Containers
| Name | Definition | Example |
|---|---|---|
| Container | A number of `Slot`s able to hold `Items`. | |
| Slot | A position in a container, either occupied with an `Item` or `Empty` | |
| Type | The type of item. | Coins, Bones, Sword. |
| Item | A combination of `Type` and `Quantity` | They pick up the items off of the floor, they found a sword and a shield. |
| Amount/Stack | The number of items occupied in a single slot | They have a stack of 400 coins in their inventory. |
| Distinct | Alias for an `Item` with a fixed stack size of 1. | They have 4 distinct items in their inventory. As they cannot be stacked. |