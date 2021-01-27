# App06: Zuul Game Console Application
*[Start by creating a GitHub repository by Using This BlueJ Template](https://github.com/BNU-CO452/App06-Zuul)*    
*[Start by creating a GitHub repository by Using This IntelliJ Ultimate IDEA Template](https://github.com/BNU-CO452/IJ-App06-Zuul2)*
## Description (10 Marks)
*The student should replace this description with a full description of the completed game* 
   
This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)   
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)   
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://www.amc.com/shows/halt-and-catch-fire/exclusives/colossal-cave-adventure)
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
## Example of Game Requirements
Out game will consist of 12 rooms based on the classic Calossal Cave Adventure and the objective is to find the hidden treasure which is in a room that is difficult to find.  Some of the rooms have items that must be used in order to progress.
### Item List
1. Tennis racquet
2. Ball can't be picked up without having a tennis racquet.

## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 
![Use Case Diagram](https://github.com/Kabudzio/App06-Zuul/blob/main/BlueJ-App06/Use%20Case%20Diagram1.jpg?raw=true)  
### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a class diagram of their completed game* 
The design must be an extension of this basic design.   
![Basic Design](https://github.com/Kabudzio/App06-Zuul/blob/main/BlueJ-App06/Class%20Diagram1.jpg?raw=true)
*The student should include a more detailed Class Diagram *
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
* 1	East from outside	“Go East”	Entered Bank	Entered Bank
* 	
* 2	South from Outside	“Go South”	Entered Garage	Entered Garage	
* 3	North from outside	“Go North”	Error	Error
* 	
* 4	West from outside	“Go West”	Error
* 	Error
* 	
* 5	West from Bank	“Go West”	Entered outside	Entered outside	
* 6	North from bank	“Go North”	Error
* 	Error1	East from outside	“Go East”	Entered Bank	Entered Bank
* 	
* 	
* 7	South from bank	“Go South”	Entered Staff	Entered Staff	
* 8	East from bank	“Go East”	Error
* 	Error
* 	
* 9	North from Staff	“Go North”	Entered Bank	Entered Bank	
* 10	South from staff	“Go South”
* 	error	error	
* 11	West from staff 	“Go West”
* 	Entered Garage	Entered Garage	
* 12	East from staff	“Go East”
* 	Entered Corridor	Entered Corridor	
* 13	North from garage	“Go North”	Entered outside	Entered outside	
* 14	South from garage	“Go South”
* 	error	error	
* 15	West from garage	“Go West”
* 	error	error	
* 16	East from garage	“Go East”
* 	Entered Staff	Entered Staff	
* 17	North from corridor	“Go North”	error	error	
* 18	South from corridor	“Go South”
* 	Entered Toilets	Entered Toilets	
* 19	West from corridor	“Go West”
* 	Entered Staff	Entered Staff	
* 20	East from corridor	“Go East”
* 	Entered Security	Entered Security	
* 21	North from Toilets	“Go North”	Entered Corridor	Entered Corridor	
* 22	South from Toilets	“Go South”
* 	error	error
* 	
* 23	West from Toilets	“Go West”
* 	error
* 	error
* 	
* 24	East from Toilets	“Go East”
* 	error
* 	error
* 	
* 25	North from Security	“Go North”	error	error	
* 26	South from Security	“Go South”
* 	error	error	
* 27	West from Security	“Go West”
* 	Entered Corridor	Entered Corridor	
* 28	East from Security	“Go East”
* 	Entered Safe	Entered Safe	
* 29	North from Safe	“Go North”	error
* 	error
* 	
* 30	South from Safe	“Go South”
* 	error
* 	error
* 	
* 31	West from Safe	“Go West”
* 	Entered Security	Entered Security	
* 32	East from Safe	“Go East”
* 	error
* 	error
* 	
* 33	Use Drink	Use Drink	Increased Energy	Increased Energy	
* 34	Use Money	Use Money	Increased Score	Increased Score	
* 35	Use Key	Use Key	Won game	Won game	
* 36	Use key outside safe	Use Key	Cannot use message	Cannot use message	
* 37	Use Drink with no drink	Use Drink	Nothing was increased	Nothing was increased	
* 38	Use Money with no money	Use Money	Nothing was increased
* 	Nothing was increased
* 	
* 39	Use Key with no key	Use Key	No changed to the game	No changes to the game	
* 40	Take Item	Take	Took Item	Took Item	
* 41	Lose energy	go east	Lost energy when moving between rooms	Lost energy when moving between rooms
	


   
![Example Game](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-01.jpg)
## Programming Issues (20 marks for 10 issues)
* 1 The code is not very reusable making it longer than it should be.
* 2 Items can be used infinite amount of times.
* 3 Items can be picked up infinite amount of times as well.
* 4 Items couldn't be picked up altough declared correctly in BlueJ.
* 5 Program accepts only one version of a command and will treat upper case as a different word.
* 6 Energy could rise infinitly.
* 7 Energy doesn't drop when going between rooms. fixed
* 8 Game didn't detect key in the code. fixed
* 9 Null pointer exceptions were diffictult to identify.
* 10 The code was hard to orginise.
## Application Evaluation (10 Marks for 5 improvements)
* 1 The game can be extended by adding more rooms to it.
* 2 The game could have more items to be picked up that would have different effects.
* 3 Game could use riddels to extend the play time and make it more fun and difficult to progress
* 4 The game could be constructed of a larger amount of levels contaning different sets of rooms.
* 5 The game could use a better interface that would communicate more inf