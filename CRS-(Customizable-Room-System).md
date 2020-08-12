# Customizable Room System

The CRS is a system that allows defining the necessary GUI Elements for creating a room for any given game through the database.  
This allows developers of minigames to define the necessary options for their game through the framework, without creating individual assets and scripts.

## Example:
 
A session for a game can have between **1-5 rounds**.  
With the CRM a **slider** with the values 1 to 5 can be defined in the database instead of a manual handling through Unity.


Database Entry             |  Result
:-------------------------:|:-------------------------:
![SWTP_Screen_1](https://user-images.githubusercontent.com/62216336/89995652-0a063d00-dc8a-11ea-8a1c-efe58d842e85.png)  |  ![SWTP_Screen_2](https://user-images.githubusercontent.com/62216336/89997227-2a36fb80-dc8c-11ea-8aa8-689bdce0144e.png)

## How To Use

You are in the following position:
- You have created a game
- You integrated your release into the framework git
- Now you want to define things like:
  - How many players do I need min. - max. ?
  - How many rounds will be played ?
  - Which game mode will be played ?

This is where the CRS comes into play.

1. Make an entry for your game  
   Go into the [Firebase](https://console.firebase.google.com/project/swt-p-ss20-profcollector/overview) -> Database -> Realtime Database.  
   Here you will find the branch **Games**. Under this branch you look for the next free number. TBD

