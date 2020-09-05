# Customizable Room System

The CRS is a system that allows defining the necessary GUI Elements for creating a room for any given game through the database.  
This allows developers of minigames to define the necessary options for their game through the framework, without creating individual assets and scripts.
These options can be split into two parts:
- Options for the game (like rounds or playmode)
- Options for the players (betting cards or choosing a team)

## Example: GameLobbyOptions
 
A session for a game can have between **1-5 rounds**.  
With the CRS a **slider** with the values 1 to 5 can be defined in the database instead of a manual handling through Unity.


Database Entry             |  Result
:-------------------------:|:-------------------------:
![SWTP_Screen_1](https://user-images.githubusercontent.com/62216336/89995652-0a063d00-dc8a-11ea-8a1c-efe58d842e85.png)  |  ![SWTP_Screen_2](https://user-images.githubusercontent.com/62216336/89997227-2a36fb80-dc8c-11ea-8aa8-689bdce0144e.png)

## Example: PlayerLobbyOption
A player has to **bet a card** before playing.
With the CRS the option **cardOffer** can be defined in the database instead of a manual handling through Unity.

Database Entry             |  Result
:-------------------------:|:-------------------------:
![SWTP_Screen_3](https://user-images.githubusercontent.com/62216336/90134977-40b78280-dd72-11ea-9219-6efcab409349.png)|  ![SWTP_Screen_4](https://user-images.githubusercontent.com/62216336/90134983-41e8af80-dd72-11ea-96f7-cb7a4761297b.png)


# How To Use

You are in the following position:
- You have created a game
- Now you want to define things like:
  - How many players do I need min. - max. ?
  - How many rounds will be played ?
  - In which team will the players be ?

### This is where the CRS comes into play.  
There are 3 steps to integrate your game into the framework:   
 
### 0. Integrate the necessary files into your game
   - GameServer.cs
   - SimpleJSON.cs
   - ServerLoadingScene.unity  

   These files can be found [here](https://www.dropbox.com/sh/tugff6478esyile/AAA9nKHLIsedqLFTtisdLkFFa?dl=0).  
   An example project for how to integrate the files can be found in this [GitHub-Repository](https://github.com/jsbn60-sys/UnityExample).  

### 1. Make a database entry
   Go into the [Firebase](https://console.firebase.google.com/project/swt-p-ss20-profcollector/overview) -> Database -> Realtime Database.  
   Here you will find the branch **Games**. Under this branch you look for the next free number.  
   Under this number you make an entry with:  
   - gameLobbyOptions -> (Syntax specified below)
   - gameName -> (Name of your game, also relevant for directory and executable file names)
   - maxPlayers -> (Maximum amount of players in your game)
   - minPlayers -> (Minimum amount of players in your game)
   - playerLobbyOptions -> (Syntax specified below)

### 2. Push your release
   All releases are pushed to this GitHub-Repository (TBD).  
   It has the following structure:
   - Framework
     - Windows
       - Framework_Windows_Release
     - Linux
       - Framework_Linux_Release
     - MacOSX
       - Framework_MACOSX_Release
   - Games
     - Test
       - Windows
         - Test_Windows_Release
       - Linux
         - Test_Linux_Release
       - MacOSX
         - Test_MACOSX_Release
      - Dixit
        - ...
   
   Create a directory in *Games* named after the *gameName* entry you made in the database.  
   Now create three directories *Windows, Linux, MACOSX*. In these directories you put your releases for the different OS.  
   After this is done, push and merge your changes.
  
## GameLobbyOptions:  Rules
The GameLobbyOptions define the different options a host has when creating a room.  
An example of this can be found above.  
To create game lobby options go to your games database entry in the Firebase and edit *gameLobbyOptions*.  
If you don't want any additional options for your game set it to *None*.  
For more options you have to create a structure of rows and elements like the following:

![SWTP_Screen_5](https://user-images.githubusercontent.com/62216336/90139770-16b58e80-dd79-11ea-9715-b6b0c82ba89c.png)

#### Currently this system supports 3 types of GUI elements:
  - Labels
  - [Dropdown Menues](https://github.com/thm-mni-ii/SWT-P_SS20_ProfCollector/wiki/Dropdown)
  - [Sliders](https://github.com/thm-mni-ii/SWT-P_SS20_ProfCollector/wiki/Slider)

#### There are three rules for rows and elements:
  - Always use a *label* followed by a *non-label-element* 
    (So label, slider, dropdown would not be acceptable)
  - A row can have 2 or 4 elements:
    - 2 = 1xLabel + 1xNon-Label
    - 4 = 2xLabel + 2xNon-Label
  - Use as many rows as you need


## PlayerLobbyOption: Rules
The player lobby option defines additional options for a player in a game.  
This could be choosing a team or offering a card.
To create player lobby options go to your games database entry in the Firebase and edit *playerLobbyOption*.  
The framework currently supports the following options:
  - normal -> No additional features
  - cardOffer -> Players must bet a card to play
  - teams -> Players can choose a team







