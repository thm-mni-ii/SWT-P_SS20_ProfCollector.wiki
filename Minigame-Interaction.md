# Minigame Interaction
## Idea
The framework is supposed to act as a launcher for the minigames.  
For each of these minigames a subserver is created that handles networking between clients.
## Problem
We are using Mirror for networking in the framework. This mainly means using the *NetworkManager* component that extends
the *NetworkManager* of UNet and improves it.  
Mirror also provides an specialized *NetworkManager* called *NetworkRoomManager*, that implements functionality for the room system, which we will need for launching the games.

Sadly we realized that the *NetworkManager* component is implemented as a singleton and that subservers are a concept that is not supported by UNet or Mirror, so we won't be able to use Mirror for the subservers.  
Another option would be to use Telepathy, the TPC networking framework that Mirror is based on, but this would mean we have to take care of all serialization/deserialization.  

## Solution

### 1.0 Solution
Our solution is to start the minigames as seperate processes so they can have their own Mirror NetworkManager.  
While the minigame is running the framework is hidden and waits for the process of the minigame to end.

#### Pros:
- The minigames can use all Mirror functionality
- The development process of the minigames is independent from the framework

#### Cons:
- 2 Unity games are running at the same time, this might be very inefficient
- Having minigames start in a seperate window is bad from a UX perspective
- Starting the processes needs to be OS independent
- Communication between framework and minigame is more complicated
- We need to provide a system for the minigame developers that will start their server automatically

### 1.1 Solution
Previously we stored the finished build of the minigames in a directory called *Games* in our Unity project.  
This solution did not work, because this self made folder won't be included in the build of the framework.
Unity offers a solution for this.  
All files that are included in the *StreamingAssets* directory will be included directly in the build project.  
Sadly this is no solution for us, because there are file/class duplicates when including a whole built Unity project
in the *StreamingAssets* directory.  
Because of this the framework won't be able to built (A workaround would be zipping the minigame,
but this would be even more work).  

The current solution is a new directory structure:

- ExampleBuild
  - Framework
  - Games
    - Dixit
    - Overcooked
    - ProfCollector

Instead of storing the games in the framework, the built framework and games will be in directories next to each other.  
This means that there will be a new git repository, that stores the current release of the framework and the current release of all games
in the given structure.  
For this only the path to the .exe of the game had to be updated.  

### 1.2 Solution
The previous structure is not changed. The only update that is made is the [Customizable Room System](https://github.com/thm-mni-ii/SWT-P_SS20_ProfCollector/wiki/CRS-(Customizable-Room-System)), which is described on its own wiki page.

## Implementation
The implementation of the system is shown in the following videos:  
1. https://www.youtube.com/watch?v=b-6ObHm_GGI (Initial Idea)
2. https://www.youtube.com/watch?v=8e3KgSs9_Qc&ab_channel=JohnBeinecke (Update)
3. https://www.youtube.com/watch?v=U71ITH78-GU&ab_channel=JohnBeinecke (CRS)

It relies on three files:
- #### GameServer.cs:  
  Extension of Mirror's *NetworkManager* that reads the playerInfo on start and automatically hosts the server or 
  connects to it.  
  After that it loads the player prefab into the game's scene, both are provided by the developers of the 
  minigame.
- #### ServerLoadingScene.unity
  The starting scene for all minigames.  
  It contains the GameServer object and shows a loading screen, while the client is connecting.
- #### SimpleJSON.cs  
  Simple JSON framework for writing and reading files for communication between framework and minigame ([Source](https://pypi.org/project/simplejson/)).


The newest version of these files can be found here: https://www.dropbox.com/home/UnityData  
The example implementation from the video can be found here: https://github.com/jsbn60-sys/UnityExample
