# App06: Zuul Game Console Application
*[Start by creating a GitHub repository by Using This BlueJ Template](https://github.com/BNU-CO452/App06-Zuul)*    
*[Start by creating a GitHub repository by Using This IntelliJ Ultimate IDEA Template](https://github.com/BNU-CO452/IJ-App06-Zuul2)*
## Description (10 Marks)
*The student should replace this description with a full description of the completed game* 

This is a game about a simple objective to kill the king, that has raised ruin and rage amongst the big city that one was full of life. You will start at your safe-house and will have to go to the bank in order to get some money and with that money you will have to buy items in order to defeat the king and also included in the game is a hidden blade. You can get the item at the start and you will have to travel across the woods and meet foes that will get in your way, in order to find a special item to defeat the king and sneak through his guards and fulfil your purpose as an unknown hero.

## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 rooms for individual programmers,  12 rooms for a team of two and 16 rooms for a team of 3.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.
## Example Zuul Rooms
![Zuul Starting Rooms](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-00.jpg)
## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 
![](https://github.com/MohammedAhmed1-cell/CO452---Mohammed/blob/master/App%2006/Screenshot%202020-12-21%20at%2015.39.36.png)
### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a class diagram of their completed game* 
The design must be an extension of this basic design.   
![](https://github.com/MohammedAhmed1-cell/CO452---Mohammed/blob/master/App%2006/Screenshot%202020-12-08%20at%2011.20.58.png)
*The student should include a more detailed Class Diagram *

The map of my game (Mostly in command form)

0 - Inn - 'go Door' - ('4' West end)

1 - Shop - 'go Door' - ('4' West end)

2 - Bank - 'go Door' - ('5' East end)

3 - Safehouse - 'go Door' - ('5' East end)

4 - West end - 'go Door' - (0, Inn, 'go North' - 1, Shop, 'go South' - 9, City centre, 'go East')

5 - East end - 'go Door' - (3, Safehouse, 'go North' - 2, Bank, 'go South' - 9, City centre, 'go West' - 6, City hall, 'go East')

6 - City hall - (5, East end)

7 - (8, Barracks)

8 - (9, 'go South', City centre - 7, 'go North', Castle)

9 - City centre - (8, 'go North', Barracks - 10, 'go South', Woods, - 4, West end - 5, East end)

10 - Woods - (9, 'go North', City centre - 11, 'go South', Caves)

11- Caves - (10, 'go North, Woods)

## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | Directions  | 'go Door' | Door has been opened | Exit has been opened, You are in East end | |    
| 02 | Directions (misspelled) | 'go Esat' | Exit has been blocked | Exit has been blocked | |    
| 03 | Directions | go East | You are in City Hall | you are in City Hall | |
| 04 | Directions | go north | Exit has been blocked | Exit has been blocked|
| 05 | Start | void main() | You are in Safehouse | You are in Safehouse| You are supposed to start in the safehouse |
| 06 | Item | take Money | The item has been taken | The item has been taken | When you go into the bank |
| 07 | Item | take blade | The item has been taken | The item has been taken | When you take the blade it will say you haven taken item and a description of the blade. |
| 08 | Direction | go west | You are in the west end of the street |You are in the west end of the street | When I inputted 'go West' I went to the city centre then I inputed 'go west' without the capital letter for 'West', I ended up at the west end of the street.
| 09 | Shop Items | buy Sword | The item has been brought | The item has been brought |
| 10 | Shop Items | buy Sheild | The item has been | The item has been brought |
| 11 | Drop | drop Sword | Item has been dropped | The item has been dropped |
| 12 | Fight | fight Bandit | You have beaten this opponent | You have beaten this opponent |
| 13 | Directions | go Back | You are in the woods | You are in the woods | When I defeat the bandit and go south into the caves then I have to type 'go Back' to go back to the woods and also the exit will open as well. |
| 14 | Negotiate | negotiate Insideman | You need to get to the caves etc..| You need to get to the caves etc..|
| 15 | Score | fight Bandit | Your score is, 50 | Your score is 50 |
| 16 | Score | take Cloak | Your score is, 15 | Your score is, 15 |
| 17 | Energy | fight Guard | Energy lost 10 | Your energy is, 90 |
| 18 | Energy | fight Bandit | Energy lost 50 | Your energy is, 50 | With the energy you start off at 100 |
| 19 | When the game ends | fight King | You have killed the king etc... | You have killed the king etc... | This is when you enter the castle and fight the king and after you have beaten the game and get a message. |
| 20 | Finishing the game | quit/fight King | The game finishes | The game finishes | When you enter 'quit' the whole terminal stops and you can quit at any point in the game and when you input 'fight King' that also stops the game. |
| 21 | Room | show | you're at etc... | you're at etc... | When in a room it will show a short description of where you are if you type in 'show', it will then show a full description of the room and where to go. |
| 22 | Negotiate | what | Insideman dialogue | Insideman dialogue | When speaking to the indsideman he will tell you about the special item that he wants you retrieve, when saying 'what' the dialogue will continue. |
| 23 | Negotiate | where | Yes indeed, I can give you a clue etc.. | Yes indeed, I can give you a clue etc.. | When saying where the insideman will give you the location of the bow. |
| 24 | Item | show map | Map of the city | Map of the city | With the map you can take it from the insideman and when typing 'show map' it will show a layout of the city. |
| 25 | Bandit | runaway | You have successfully escaped | You have successfully escaped | When facing the bandit unarmed you will have the option to runway. |
| 26 | Bandit | fight bandit (when unarmed) | You do not have the right weapons... | You do not have the right weapons... | When you fight the bandit unarmed the game will tell you to get weapons. |
| 27 | King | fight king (without blade) | The king dodged your attack... | The king dodged your attack... | You will have to take your hidden blade from the safehouse when leaving. |
| 28 | Insideman (Bow) | give Bow | You need to get to the caves... | You need to get to the caves... | When retrieving the bow, then you you have to go to the city hall and give the bow, the insideman will tel where to get the cloak. |
| 29 | Money | take Money | The item has been taken, Coins: 500 | The item has been taken, Coins: 500 | When taking the money/coins it will say the amount you have taken, so 500 coins it will show in your inventory. |
| 30 | Insideman (pay) | pay insideman | You need to get to the caves..., Coins: 400 | You need to get to the caves..., Coins: 400 | When you pay the insideman you will get the information and lose 100 coins. |
| 31 | Food | eat Food | You have eaten food, (energy gained 50) | You have eaten food, (energy gained 50) | When eaten the food you will gain 50 energy. If your energy is at 50 it will then add 50 to your current energy. |    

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
*Each member of the team must have posted at least 3 issues and a total of 10 issues*

1. There was an error message when typing 'Go'

2. Where to go when the path is blocked is with a non-capital letter and not a capital. for example, 'go West' the path is open to others, when the path is blocked its usually 'go west'.

3. The map can be a quite a handful when going from room to room.

4. For example when going north to the castle, it said 'The KingBlocks the exit' but it should have spacing
between King Blocks.

5. There are commands that don't need capitals letters but there are some that do, when playing game.

## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*

1. The 'Go' command was coming up as an error, but I managed to change it.

2. There can be improved and detailed dialogue.

3. Spacing of the words can be clearer to the player.

4. Special commands in rooms.

5. A command look, so you can see what and what your not carrying in various places.