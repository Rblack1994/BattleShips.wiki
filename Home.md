# BattleShips Game Design Document: #
---
## Team:  
Ryan Black	Aslan Chadwick      Lachlan Parrent-Seidel

##Details:  
###Game Summary
Battleships is a turn based strategy game played on a 10x10 grid where players must attempt to correctly track and destroy enemy ships by identifying their location inside the grid. There are 5 types of ships with size varying from 5-2 units in length.
The winner is the player who destroys all of the enemy’s ships first.  

###Implementation
The target platform for this project is windows pc , it will be coded in the c# language. 
![Testing](https://github.com/Rblack1994/BattleShips/blob/master/image.jpg)

**Game Screens:**    
![](PaintMenu.jpg)
**User Interface:**  

##Game Screens:  
  
##User Interface:  
  
## Gameplay:
The aim of BattleShips is to win by sinking all of your opponents ships. This is done by taking in turns to select a square within the opponents 10x10 area of water to fire at, and it is made known whether it was a "hit" on one of their ships or a "miss". Each player has five ships - an aircraft carrier, battleship, cruiser, submarine and destroyer. The game is over when every part of all of your opponents ships have been hit, as hitting every space on a ship causes a ship to "sink".
During gameplay, images of your own area of water with you ships in it and their status as to being hit or not, as well as the interface, HUD and where you have fired in your opponents body of water would all be required. On top of that, animations for the when a shot is fired into your own and enemy waters as well as sounds for a hit or miss would be needed. The game would also need to enforce the aforementioned rules to work properly.
  
##Assets:
For images, sprites for the ships, water, bombs and explosions will be required. On top of this the graphics for the user interface and HUD will also be required.
For sounds, the sound of the ships being hit and the bombs missing will be required.