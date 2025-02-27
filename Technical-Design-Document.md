# Target platform
The game will be released in the following platforms: Steam, Nintendo Switch, PlayStation 5.
The minimum specifications are still to be determined, however, as an indie 2D title, we’re expecting to use very little resources. A likely good example of specification requirements is Shovel Knight:

* OS *: Windows 7 or later.
* Processor: Intel Core 2 Duo 2.1 GHz or equivalent.
* Memory: 2 GB RAM.
* Graphics: 2nd Generation Intel Core HD Graphics (2000/3000), 512MB.
* DirectX: Version 9.0.
* Storage: 250 MB available space.

The native resolution for the game is 352x224. This is a common resolution for SNES games, as we can observe in the following link: [Widescreen - SnesLab](https://sneslab.net/wiki/Widescreen).
This resolution is easily scalable.

The window and the viewport will be modified to different standard resolutions in conjunction. Pillarboxing and letterboxing (vertical black bars and / or horizontal black bars) will be added to make sure the aspect ratio remains the same and no pixels are lost with this increase of window size.

# Architecture
The diagram, classes and their description will be written in the future, when more code has been implemented.

The external libraries that we will be using are:

* **SDL** → Manages the window, input, video, and audio. Link: [Simple DirectMedia Layer](https://www.libsdl.org/).
* **PugiXML** → Allows us to use XML for configuration files. Link: [PugiXML](https://pugixml.org/).
* **IMGui** → Will be considered for managing the GUI as it is very lightweight, but might be programmed from scratch. Link: [Dear ImGui: Bloat-free Graphical User interface for C++ with minimal dependencies](https://github.com/ocornut/imgui).

# Technology choices

This project will be programmed in C++.

The code will be based on a relatively basic SDL Game Engine created by Pol. You can check the Engine in the following link: https://github.com/AbyssWatcher64/SDL2Template.

The programming style is supposed to be simple and efficient.

Following the SOLID, DRY and KISS programming principles. 

Different design patterns will be followed from: [Design Patterns](https://refactoring.guru/design-patterns) and [Table of Contents · Game Programming Patterns](https://gameprogrammingpatterns.com/contents.html).

Variables will be written using camel case. Example:

`int lifesRemaining = 3;`

Functions will be written using pascal case. Example:

`void SubstractOneLife();`

The auto keyword will only be used when necessary, like iterators. It can also be used when it is obvious which type of variable we’ll be obtaining. For example:

```
for (auto iter = dqDoubleData.begin(); iter != dqDoubleData.end(); ++iter)
auto variable = GetWindow();
```

Curly braces will be opened on the next line. Example:
```
if (example)
{
    HelloWorld();
}
```

Indents will be created with tabs as opposed to spaces.

# Physics and collision detection systems

This game will not use any external libraries for physics and collisions. They instead will be programmed from scratch. 

In the case of Physics, they will be programmed only with math. That being said, as a top-down 2D game, it is not expected to require physics for many things.

We intend to use side-view for combats, but combats will not be in real time and instead be animations, so we don’t expect to use physics there, either.
Bounding Boxes (AABB) will be used for collision detection, alongside math (using modules, radius, etc.).

# AI and pathfinding algorithms
The AI and pathfinding algorithms will use a radius for switching the state of patrolling to chasing, and the chasing will use the Manhattan algorithm, since there will be no diagonal movement for the game. This should be restrictive enough to keep resource usage at an optimal level. 

That being said, it is still being debated whether there will be random encounters similar to the early Pokémon releases, or if there will be enemies displayed on the screen to enter combat, similar to Earthbound.

# Optimization Strategies

There are some optimization algorithms that will be used for the game.
Frustum Culling and Lazy Updates will be used to avoid the amount of resources the entities use at any given time that don’t appear on camera. Frustum Culling consists on not rendering any elements that don’t appear on camera, while Lazy Updates consists on not executing the update logic of entities that are not on the screen or near it.

Whenever it is possible, bit masks will be used to use memory resources properly.
Smart pointers will also be used when possible to avoid memory leaks, although it is important to be aware about the ownership of the pointers.

# Tooling and workflow recommendations

The tools that will be using for coding will be Visual Studio (although Visual Studio Code, Blocks, or any other text editor can also be used).

Visual Studio is preferred since it has an incorporated compiler and debugger. 
Github desktop is preferred to manage the version control.

The config files and files such as the maps (from Tiled) will need to be in XML so the nodes can be easily navigated through programming.

# Version control and collaboration practices

The game will have version control through Github. 

It will consist of the main / master branch, and secondary branches for each of the members of the game.

Each member will program in their respective branch. Once they want to integrate their branch with the main branch, they will tell the Tech Lead.

The integration of each branch will be done by the Tech Lead. It will be done by fetching and pulling from the main branch once all the changes have been implemented in the respective branch. After pulling from main and making sure everything works perfectly in both Debug and Release mode, these changes will be branched back into the Main branch.

# Delivery process

The delivery process will be done in the days previous to the handing. 
This will be done through Github releases.

Ideally, a couple of days prior to the handing, there will be no further development. Instead, all the focus will be on polishing the game for the handing, and all will be done in Release mode to avoid last-minutes issues between the Debug and Release synchronization. On the last day, only the Technical Lead will be allowed to code.

The Technical Lead will be responsible for doing the finishing touches, doing the release, and handing in the project.