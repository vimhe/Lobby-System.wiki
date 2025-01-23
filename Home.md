# Welcome to the Simple Lobby System wiki!

# How to run example project .

## UE5.4-ue5.5 Installation Instructions

1. download github project

https://github.com/vimhe/Lobby-System

2. Buy plugins " Simple Lobby System ", and download it  
create "Plugins" directory,Place the plugin in the directory.

![image](https://github.com/user-attachments/assets/dd99e841-5179-4ba3-9720-3f2b3ec4d80b)
![image](https://github.com/user-attachments/assets/5b82e07d-247d-4288-8481-a0cce5b0b527)

Right click on .uproject and click Generate Visual Studio project files

## UE4.27-ue5.3 Installation Instructions

Buy plugins " Simple Lobby System ", and add to fab library, install to Engine, and Enable " Simple Lobby System " plugins 


3. modify number of players.

![image](https://github.com/user-attachments/assets/3520a002-8d01-4d73-a14c-048df4096cc1)

4. Open example map, and run

![image](https://github.com/user-attachments/assets/9b0865de-09a2-4b84-b59f-7749491058d6)

# Blueprint Description:

![image](https://github.com/user-attachments/assets/72070ed5-0ade-45a1-835f-a08bcfcecb0e)

BP_DisplayPlayer/BP_Player: Default pawn class
LBGameInstance: Unique Game Instance, store playerName and skinIndex 
Menu Scene:
* GM_Menu : Game Mode
* Pawn_Menu: Default pawn
* PC_Menu : PlayerController
Lobby Scene:
*   GM_Lobby: Game Mode 
*   GS_Lobby: Game State Base
*   PC_Lobby: PlayerController
Game Scene:
*   GM_Game : Game Mode 
*   PC_Game : PlayerController

![image](https://github.com/user-attachments/assets/e97ddf17-9930-429e-ae58-f0a437138bff)

Start Scene: Menu.map
Lobby Scene: Lobby.map
Game Scene : mainland.map / sea.map 

![image](https://github.com/user-attachments/assets/ec30eab4-9d6b-498b-acf3-5457ce0ea673)

UMG Files

videos: [youtube](https://youtu.be/lTtF5HaS5IM)

# Function Introduction:

Input Name : 

![image](https://github.com/user-attachments/assets/b6718bcf-de3b-442b-9715-078438c61bb0)

Create Room and set room count.

![image](https://github.com/user-attachments/assets/e6791ddb-a96f-4796-abdb-6115fe968edc)

Searching room list and join:

![image](https://github.com/user-attachments/assets/51496fc8-1a40-4843-a778-feb50b8286d5)

change player skin:

![image](https://github.com/user-attachments/assets/2413b576-9030-4e2f-b724-3d2306add251)

back to menu scene , display user name.

![image](https://github.com/user-attachments/assets/dcfab82d-7e1f-40ea-849c-e62bd5b06bac)

## Lobby Scene Function:

![image](https://github.com/user-attachments/assets/691bb37f-c408-41f5-8cec-e43aafba9c30)

Map setting. 
logout player. 
start game. 

![image](https://github.com/user-attachments/assets/bee3480a-70aa-479d-8652-4b934564d7af)

chat with oher player 

![image](https://github.com/user-attachments/assets/3b8f9576-9079-4f53-88f6-c0b347ff6072)

Loding UMG 

![image](https://github.com/user-attachments/assets/d2071042-2ebf-4a59-8692-5d84eec9de44)

## Enter game scene (sea):

![image](https://github.com/user-attachments/assets/43d2fa89-95cd-45bf-8e64-b64c6fee97f3)


