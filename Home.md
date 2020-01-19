Welcome to the OPP_To_Eat_All wiki!
# itroudction
the main purpose of the project is 
create directed weighted graph with robots and fruits such that the purpose of the robots is to eat as much fruit as possible untill the game end.
there is some classes that relize the graph:
# gameClient

## Fruit
* in Fruit class we get from the server all the fruits that Belong to the game that the user choose, and place them on the graph.
we have two type of fruits:banana and apple.(the type of the banana is -1 and the type of the apple is 1). 

## KML_Logger
in KML_Logger class we create kml file that show on google earth the path that the robot Passed during the game. 
in the end of the game the user have option to open this kml file and see all the paths of all the robots during the game.
##  MyGameGUI
in this class we Represent the graph to the screen with all the robots and fruit. in addition, all the changes of the movment of the robots and frutis relized in this class.

## MyGameGui_Manual
in this class we Represent the graph to the screen with all the robots and fruit.
the user need to click on the robot and the Vertex he want the robot will go, for place the robot in manual way. 

## Robot_Algo
in Robot_Algo class we get from the server all the robots that Belong to the game that the user choose, and place them on the graph. int the bigging we place each robot near fruit So it has a good starting position. in the automatic verison, all of the robots move all the time to the fruit that close to them and eat as much as possible fruits untill the game end.

## StdDrow_GUI
with the help of this class we draw the graph. we creat all the sizes of the window that the graph is represented
in, and create the grpah by the information that we get from the server. in this class we update all the time the graph when the robots move or when robot eat a fruit.  


<img width="539" alt="T" src="https://user-images.githubusercontent.com/57071074/72688274-153b2500-3b0e-11ea-89c6-584a89ea11e0.png">


