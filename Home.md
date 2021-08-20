**Pokemon-GAME wiki**


![](https://github.com/avielc11/Pokemon_Game/blob/main/img/icon.png)


The page of the wiki:
* home -> Introducing the program

* Explanations of classes from the program -
* class Connection 
* class Edges 
* class GeoLocation 
* class Nodes 
* class Point
* class WGraph_Algo  
* class WGraph_DS 


The game gets a directed graph which represents ways and targets,
It also receives Pokemon placements from the server and places "agents" on points.

The purpose of the game is to catch a lot of Pokemon in the shortest time and "moves" as low as possible.

The movement of "agents" between vertex works by the BFS method and each "agent" searches for the nearest Pokemon.

The game also shows this in the graphical interface which is created in the GUI

**the progress of the game:**

1) The Main window will appear first and the player need to put his id and chose a level betwen 0 to 23 -> ([0,23]).

![](https://github.com/avielc11/Pokemon_Game/blob/main/img/open_screen.png)


if the player give a wrong id or level then the game will display an error message accordingly.

![](https://github.com/avielc11/Pokemon_Game/blob/main/img/error_ID.png)  


![](https://github.com/avielc11/Pokemon_Game/blob/main/img/error_level.png)

There are "options" that allow you to:
* Start the game.
* Save result -> Save the score on the PC (in the project folder) on txt file, nameof the file is "score.txt"
* Uploads the result to the server.
* Exit -> to Exit from the game.

![](https://github.com/avielc11/Pokemon_Game/blob/main/img/options.png)

Displays a message if succeeded to upload

![](https://github.com/avielc11/Pokemon_Game/blob/main/img/upload.png)


After pressing the button to start the game, the game start to run and shown on screen the "agents" move to catch the Pokemon


![](https://github.com/avielc11/Pokemon_Game/blob/main/img/GamePlay11.png)

![](https://github.com/avielc11/Pokemon_Game/blob/main/img/GamePlay0.png)



***
