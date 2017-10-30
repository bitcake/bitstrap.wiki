# UMake

UMake is an extensible build system for Unity. It allows you to configure receipts for several
targets (Windows, WebGL, etc) and build them at anytime with the push of a button.

## Features

- UMake scriptable object
- Build targets (receipts)
- Pre and Post build actions
- Command line interface

### UMake scriptable object

The UMake (`UMake.cs`) scriptable object is the centralized place where you can see all your build targets.
You'll find it at `Assets/BitStrap/Plugins/UMake/Editor/UMake.asset`. Alternatively, select it by pressing
`ctrl+alt+b` (`command+alt+b` on Mac). There you'll find a collection of all your build targets.

![UMake](images/UMake/umake.png)

By the side of each, there are shortcuts to execute its actions. We'll get there in a bit.

Also, there you can choose your `Build Path`, a folder where all builds made are found. It's a good idea to
configure one to prevent UMake from asking for a build folder every time you hit _build_. Also, if you plan to
use it form the command line, the build path is required.

### Build targets (receipts)

Build targets (`UMakeBuildTarget.cs`)