## Prerequisites

* [Java Development Kit](https://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [IntelliJ IDEA](https://www.jetbrains.com/idea/download/)
* [Gradle](https://gradle.org/install/) (Optional) Required for development, gradle wrapper can be used to run stand-alone
* [Git](https://git-scm.com/downloads/)

## Note for Eclipse Users
We support the use of IntelliJ as our IDE and assumes you use the same, support won't be given to those using alternative IDE's

### Import the repository

Start by importing the project using git (or GitHub if you're logged in)

_File -> New -> Project from Version Control -> Git_

![](https://i.imgur.com/ZTzlIfa.png)

Get the GitHub clone link from the required repository, for more details on which repositories to use see: [Repositories](https://github.com/hestia-rsps/hestia/wiki/Repositories)

![](https://i.imgur.com/hs9KRm2.png)

![](https://i.imgur.com/uFf2vg1.png)

Setup the project SDK and Import as a gradle project

![](https://i.imgur.com/NpOfFls.png)

### Setup the Workspace

Create a "libs" folder and add any [external libraries](https://github.com/hestia-rsps/hestia/wiki/Repositories)

![](https://i.imgur.com/i4bXfG9.png)

If the repository requires a settings file a `settings.example.yaml` will be provided, simply rename it to `settings.yaml` before starting.

The [Hestia game-server](https://github.com/hestia-rsps/hestia) will require a cache added in the directory `/data/cache/`
This can be specified in the settings.yaml

### Initiating the build
Once Intelli has indexed and Gradle has built you will be able to launch the server
![](https://i.imgur.com/MFAtBBh.png)