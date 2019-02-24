| Repository | Description |
| ------------- |:-------------:|
| [Game Server](https://github.com/hestia-rsps/hestia) | The main game server an instance equals one world<br> on the world list. Supports up to 2048 players |
| [File Server](https://github.com/hestia-rsps/hestia-file-server)      | Distributes cache game files |
| [Social Server](https://github.com/hestia-rsps/hestia-social-server) | Server which tracks live worlds and handles lobby/game log-in's and all social communications (friends, ignores, messages & friends chat channels) |
| [Server Core](https://github.com/hestia-rsps/hestia-server-core) | Library of features used across multiple repositories |
### Dependencies
All servers require the core library
* [hestia-server-core.jar](https://github.com/hestia-rsps/hestia-server-core/releases)

Add the release jar to a "libs" folder in the main project directory of a server