[Components](https://github.com/junkdog/artemis-odb/wiki/Component) are storage classes, they hold data or are themselves a toggle or flag.

## General components
| Component Class | Component Function | Usage |
| --- | --- | --- |
| Renderable | If the entity is displayed as part of an update system (mob, player, bot) | Read-only |
| NetworkSession | The connection from the entity to a networked client | Read-only |
| ClientIndex | Stores the index of the player/mob used by the client, (only used for updating, otherwise see entity.id) | Read-only |
| Mob | Whether an entity is a "mob" | Read-only |
| Player | Whether an entity is a "player", this includes bots. | Read-only |
| Size | the vertical and horizontal bounds of the entity. Used by players, mobs & objects. | - |
| Type | The id of the mob type | - |

## Map components
| Component Class | Component Function | Usage |
| --- | --- | --- |
| Position|- The coordinates in 3d space: x, y & plane | - |
| PlayerViewDistance | How far away an entity can see players, in tiles. | Read-only |
| MobViewDistance | How far away an entity can see mobs, in tiles. | Read-only |
| Viewport | the local entities within view distance | Read-only |

## Movement components
| Component Class | Component Function | Usage |
| --- | --- | --- |
| Mobile | Whether the entity is able to move. | - |
| Interact | A destination to move within interact distance of | Interact.interact |
| Navigate | Coordinates to navigate to | Navigate.navigate |
| Move | A location to instant move to (synonymous with teleport)| - |
| Moving | Whether an entity is in the process of instant moving | Read-only |
| Walk | A single step towards the next destination | Read-only |
| Walking | Whether an entity is currently in the processing of walking | Read-only |
| Run | A second step towards the next destination, combined with the Walk step moves twice as fast (runs) | Read-only |
| Running | Whether an entity has run toggled | - |
| Steps | Storage of all the future calculated steps | Read-only |
| ShiftPosition | Moves the entities position | Read-only |

## Updating components
| Component Class | Component Function | Usage |
| --- | --- | --- |
| Face  |  a coordinate to [face] or a delta direction to [turn] | Face.kt/turn |
| Facing | the coordinate that the entity is facing | Read-only |
| Watch  | an entity id to continuiously watch | Watch.watch |
| Watching  | the entity id that is being watched | Read-only |
| Appearance  | refresh the entities appearance | updateAppearance() |
| AppearanceData  | the md5 hash and byte array of entities appearance data | Read-only |
| BatchAnimations  | Unknown usage. | - |
| ColourOverlay  | changes the entire entity a different colour | ColourOverlay.colour |
| CombatLevel  | The level of the entity | - |
| Damage  | The hit `marker`'s displayed | Read-only |
| DisplayName  | The name of the entity | - |
| ForceChat  | Chat message to say without displaying | ForceChat.force |
| ForceMovement  | Smoothly moves entity without navigation | ForceMovement.force |
| MobModelChange  | Changes a mob's models, colours or textures | MobModelChange.change |
| PlayerMiniMapDot  | Changes other players minimap dots to "p"'s | - |
| TimeBar  | Displays a white time bar | TimeBar.time |
| Transform  | Transforms the entity into a mob | Transform.transform |
| UpdateClanMember  | Updates player for if they are in the same clan chat | UpdateClanMember.updateClanChat |
| UpdateCombatLevel  | Refreshes `CombatLevel` | - |
| UpdateDisplayName  | Refreshes `DisplayName` | - |
