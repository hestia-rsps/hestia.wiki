| Name | Definition | Example |
|---|---|---|
| [Entity](entities) | | Player, Mob, Object or Item |
| Content | A gameplay experience made of combined core mechanics ||
| Server core | Library with shared server functionality ||
| Core mechanics | A low-level game interaction ||

## Client

| Name | Definition | Example |
|---|---|---|
| Deob | Short for de[obfuscation](https://en.wikipedia.org/wiki/Obfuscation_(software)). Generally referring to a reversed engineered game client. ||
| Updating | The method of transmitting player and non-player character information to the client. [In-depth reading](https://patents.google.com/patent/EP2425602B1/en) ||
| GPI | The method of updating players. Speculated to stand for Global Player Indexing. ||
| GNP | The method of updating non-player characters. Speculated to stand for Global NPC Positions. ||

## Content

## Technical
| Name | Definition | Example |
|---|---|---|
| Step | Movement from one `Position` to another. | Walking from Edgeville to Varrock will take 143 steps. |
| Event | See [Artemis odb contrib](https://github.com/DaanVanYperen/artemis-odb-contrib/wiki/EventBasics) | |
| Action | An `Event` performed by an `Entity` a set aim or goal | |
| Task | A suspendable process | |

### UI

| Name | Definition | Example |
|---|---|---|
| Interface | An in-game screen for viewing information. An interface is an array of `Component`'s. Also known as a `Screen`. | Login screen, Lobby menu, Chat, Minimap, Inventory |
| Component | A child of an `Interface` that enables a user to perform a function. Also known as a `Widget` | <ul><li>Container</li><li>Rectangle</li><li>Text</li><li>Sprite</li><li>Model</li><li>Button</li><li>Tooltip</li></ul> |
| Gameframe | The main in-game `Interface` which holds the `Minimap`, `Control Panel`, `Chatbox` and other in-game interfaces. ||
| Control Panel | The `Interface` which surrounds the inventory of the player. Also known as `Tabs` or `Ribbon`. ||
| Tooltip | Message shown when cursor is positioned over another `widget` | Stats menu "Current Xp:" |
| Model | Representation of a physical body using a collection of points in 3D space | The player (Head, Body, Legs), all items, objects, some `Interface` backgrounds. |
| Sprite | A computer graphic | The login button is made up of 3 sprites: normal, hover and select. |
| Developer Console | Interface for entering commands, opened by pressing the ` key | |
| Fullscreen | A `Interface` which takes up the entire game screen. | World Map, Login, Lobby |
| Main screen| A `Interface` shown in the centre of the game screen. | Items Kept on Death, Price-Checker, Graphics Options |
| Background| A `Interface` shown behind the `Main screen` | Black background or Fade to black |
| Overlay| A `Interface` which sits on top of the game screen without interfering with game-play. | Godwars kill count, Vinesweeper points, Soul Wars scoreboard |
| Chatbox | A `Interface` shown on top of the Chat interface. | Milestone, Dialogue, Destroy Item, Item Search |
| Menu | A `Interface` shown on the `Control Panel` | Combat Styles, Quest Journal, Inventory, Magic Spellbook, Friends List, Notes |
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