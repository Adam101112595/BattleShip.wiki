# Battleships File Descriptions

## Battleships/src

**DeploymentController.vb**

Manages the interactions at the end of the game
- Draw endgame screen (show win/lose)
- Handle user input

**DiscoveryController.vb**
Manages the input during gameplay
- Clicking mouse will attack locations
- Draws game as things happen

**GameLogic.vb**
Game Loop that creates the game and calls load and unload game resources
-Music, the screen

**GameController.vb**
Controls game, manage user input and display the games current state
- Returns game state, indicating what is being displayed
- You can start game
- Code “listens” for user input and changes to display those changes

**GameResources.vb**
This is called when the game needs to load resources into memory to be used

**GameState.vb** 
Used to display different states of gameplay
- If the game requires to show the main menu, it will call the main menu game state

**MenuController.vb**
Handles drawing menu drawing and user interactions 
- Eg draw setup and user ca click to choose difficulty 

**HighScoreController.vb**
Controls collecting and displaying high score data
- Saved into txt file


**UtilityFunctions.vb**
Mouse drawing and interacting utilities
- Also draws player ships and grid
- Gameplay related functions and images

**DeploymentController.vb**
Controls player actions during ship deployment state
- Select and place ships
- Draws deployment screen and which ships can be deployed

