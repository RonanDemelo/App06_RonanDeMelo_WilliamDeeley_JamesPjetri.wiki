# App06: Zuul Game Console Application

## Description (10 Marks)
*The student should replace this description with a full description of the completed game* 
This game is a prison escape game where there are 4 different ending. In the game the player has to find different way to escape the prison and tryong getting the highest score.

## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
![UML Digram](https://github.com/RonanDemelo/App06_RonanDeMelo_WilliamDeeley_JamesPjetri/blob/main/UML.png)
*The student should add a use case diagram summarising the functionality of the game* 
![Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App06%20Use%20Cases.jpg)  
### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a class diagram of their completed game* 
The design must be an extension of this basic design.   
![Basic Design](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App06-classes.jpg)
*The student should include a more detailed Class Diagram *
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | South from Valley  | "Go South" from valley | Enter Slit |  | |    
| 02 | West from Valley | "Go West" from valley | No exit message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |   

[Testing Terminal](https://github.com/RonanDemelo/App06_RonanDeMelo_WilliamDeeley_JamesPjetri/blob/main/Testing.txt)
[Testing Table](https://github.com/RonanDemelo/App06_RonanDeMelo_WilliamDeeley_JamesPjetri/blob/main/Testing.docx)
 
## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Example Game](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-01.jpg)
## Programming Issues (20 marks for 10 issues)
Ronan
When writing code for the door I wanted each exit of a room to be able to be locked instead of the whole room being locked as this would allow the room to have multiple entrances. Changing the code for this was fairly easy but it caused another issue where the game wouldn’t recognise the doors as locked. Another issue I had was if there were multiple items the game bugged and wouldn’t let you pick it up. We fixed this by changing the amount the player can take to 1. Another issue I had was when unlocking a room before you tired to go into it would result in the game breaking.

William
no stable failure or win state.
Items removing after use.
None being an inventory entry. So, it listed none among the items a player picks up

James
The player Couldn’t enter some rooms.
Use command didnt work.
Items didnt disappear after pickup.
lowercaseing didnt work.

## Application Evaluation (10 Marks for 5 improvements)
This Application is a fairly decent game but won’t be enjoyable to play. To improve the game, we would suggest having a timer of how long the player can take to escape the prison, if they don’t make it outside in the given time, they will lose the game. This will make the players think on their feet and push them to make harder choices e.g., risk getting caught or getting more points. Another improvement we would like is to add a map as this would allow the player to navigate easily. we also want to add more room for the player to navigate through as this would allow the player to get more points by finding more areas to explore and getting more items, it will also allow the game to be more intricate. We also wanted to add stats so the player can be good at certain skills like lockpicking, climbing etc. One main feature we wanted to add was for there to be a guard that can catch the player.