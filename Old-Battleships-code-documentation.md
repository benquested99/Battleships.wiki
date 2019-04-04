**Deployment controller.VB**
- The DeploymentController controls the players during the deployment phase.

_Public sub HandleDeploymentInput_
- Handles user input for Deployment phase of the game.
- Involves selecting the ships, deploying the ships, changing the direction of the ships to add, randomising deployment, and then ending deployment

_Private Sub DoDeployClick_
- The user has clicked somewhere on the screen, check if its is a deployment and the current ship if that is the case.
- If the click is in the grid it deploys to the selected with the indicated direction

_Private Sub DrawDeployment_
- Draws the deployment screen showing the field and the ships that the player can deploy.
(There's a few commented lines of code in this sub)

_Private Sub GetShipMouseIsOver_
- Gets the ship that the mouse is currently over in the selection panel.
- Returns the ship selected or none

-----------------------------------------------------------------------------------
**DiscoveryController.VB**
- The battle phase is handled by the DiscoveryController.
- Handles input during the discovery phase of the game.
- Escape opens the game menu. Clicking the mouse attack a location.

_Private Sub DoAttack_
- Attack the location that the mouse if over.
_Private Sub DrawDiscovery_
- Draws the game during the attack phase.

------------------------------------------------------------------------------------
**EndingGameController.VB**
- The EndingGameController is responsible for managing the interactions at the end of a game.
- Draw the end of the game screen, shows the win/lose state

_Private Sub HandleEndOfGameInput_
- Handle the input during the end of the game. Any interaction will result in it reading in the highsSwinGame.

------------------------------------------------------------------------------------
**GameController.VB**
- The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

_Property CurrentState_
- Returns the current state of the game, indicating which screen is currently being used
- Value: The current state
- Returns the current state

_Property HumanPlayer_
- Returns the human player.
- Value: The human player
- Returns the human player

_Property ComputerPlayer_
- Returns the computer player.
- Value: The computer player
- Returns the computer player

_Sub New_
- bottom state will be quitting. If player exits main menu then the game is over
- at the start the player is viewing the main menu

_Public Sub StartGame_
- Starts a new game.
- Creates an AI player based upon the _aiSetting.

_Private Sub EndGame_
- Stops listening to the old game once a new game is started

_Private Sub GridChanged_
- Listens to the game grids for any changes and redraws the screen when the grids change
- Sender: The grid that changed
- args: not used

_Private Sub AttackCompleted_
- Listens for attacks to be completed.
- Sender: The game
- Result: The result of the attack
- Displays a message, plays sound and redraws the screen

_Public Sub EndDeployment_
- Completes the deployment phase of the game and switches to the battle mode (Discovering state)
- This adds the players to the game before switching state.

_Public Sub Attack_
- Gets the player to attack the indicated row and column.
- Row: The row to attack
- Col: The column to attack
- Check the attack results once the attack is complete

_Private Sub AIAttack_
- Gets the AI to attack.
- Check the attack results once the attack is complete

_Private Sub CheckAttackResult_
- Checks the results of the attack and switches to Ending the Game if the result was game over.
- Result: Result of the last attack
- Gets the AI to attack if the result switched to the AI player.

_Public Sub HandleUserInput_
- Handles the user SwinGame.
- Reads key and mouse input and converts these into actions for the game to perform. The actions performed depend upon the state of the game.

_Private Sub DrawScreen_
- Draws the current state of the game to the screen.
- What is drawn depends upon the state of the game.

_Public Sub AddNewState_
- Move the game to a new state. The current state is maintained so that it can be returned to.
- State: The new game state

_Public Sub SwitchState_
- End the current state and add in the new state.
- newState: The new state of the game

_Public Sub EndCurrentState_
- Ends the current state, returning to the prior state

_Public Sub SetDifficulty_
- Sets the difficulty for the next level of the game.
- Setting: The new difficulty setting

-------------------------------------------------------------------------
**GameResources.VB**

_Public Function GameFont_
- Gets a Font Loaded in the Resources
- Font: Name of font
- Returns the font loaded with this name

_Public Function GameImage_
- Gets an Image loaded in the Resources
- Image: Name of image
- Returns the image loaded with this name

_Public Function GameSound_
- Gets a sound loaded in the Resources
- Sound: Name of sound
- Returns the sound loaded with this name

_Public Sub Load Resources_
- The Resources Class stores all of the Games Media Resources, such as Images, Fonts, Sounds, Music.

------------------------------------------------------------------------
**GameState.VB**
- The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.

_Public Enum GameState_
- ViewingMainMenu (The player is viewing the main menu.)
- ViewingGameMenu (The player is viewing the game menu)
- ViewingHighScores (The player is looking at the high scores)
- AlteringSettings (The player is altering the game settings)
- Deploying (Players are deploying their ships)
- Discovering (Players are attempting to locate each others ships)
- EndingGame (One player has won, showing the victory screen)
- Quitting (The player has quit. Show ending credits and terminate the game)

--------------------------------------------------------------------------
**HighScoreController.VB**
- Controls displaying and collecting high score data.
- Data is saved to a file.

_Public Function CompareTo_
- Allows scores to be compared to facilitate sorting
- obj: The object to compare to
- Returns a value that indicates the sort order

_Private Sub LoadScores_
- Loads the scores from the highscores text file.
- The format is
  "# of scores
  NNNSSS"
  Where NNN is the name and SSS is the score

_Private Sub  SaveScores_
- Saves the scores back to the highscores text file.
- The format is
  "# of scores
  NNNSSS"
  Where NNN is the name and SSS is the score

_Private Sub DrawHighScores_
- Draws the high scores to the screen.

_Public Sub HandleHighScoreInput_
- Handles the user input during the top score screen.

_Public Sub ReadHighScore_
- Read the user's name for their highsSwinGame.
- Value: The player's sSwinGame
- This verifies if the score is a highsSwinGame.

---------------------------------------------------------
**MenuController.VB**
- The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

_Module Menu Controller_
- The menu structure for the game.

_Public Sub HandleMainMenuInput_
- Handles the processing of user input when the main menu is showing

_Public Sub HandleSetupMenuInput_
- Handles the processing of user input when the main menu is showing

_Public Sub HandleGameMenuInput_
- Handle input in the game menu.
- Player can return to the game, surrender, or quit entirely

_Private Function HandleMenuInput_
- Handles input for the specified menu.
- Menu: the identifier of the menu being processed
- Level: the vertical level of the menu
- xOffset: the xoffset of the menu
- Returns false if a clicked missed the buttons. This can be used to check prior menus.

_Public Sub DrawMainMenu_
- Draws the main menu to the screen.

_Public Sub DrawGameMenu_
- Draws the Game menu to the screen

_Public Sub DrawSettingsMenu_
- Draws the settings menu to the screen
- Also shows the main menu

_Private Sub DrawButtons_
- Draw the buttons associated with a top level menu.
- Menu: The index of the menu to draw

_Private Sub DrawButtons_
- Draws the menu at the indicated level.
- Menu: The menu to draw
- level: The level (height) of a menu
- xOffset: The offset of the menu
- The menu text comes from the _menuStructure field. The level indicates the height of the menu, to enable sub menus. The xOffset repositions the menu horizontally to allow the submenus to be positioned correctly.

_Private Function IsMouseOverButton_
- Determined if the mouse is over one of the button in the main menu.
- Button: the index of the button to check
- Returns true if the mouse is over that button

_Private Function IsMouseOverButton_
- Determined if the mouse is over one of the button in the main menu.
- Button: the index of the button to check
- level: The level (height) of a menu
- xOffset: The offset of the menu
- Returns true if the mouse is over that button

_Private Sub PerformMenuAction_
- A button has been clicked, perform the associated action.
- Menu: the menu that has been clicked
- Button: the index of the button that was clicked

_Private Sub PerformMainMenuAction_
- The main menu was clicked, perform the button's action.
- Button: the index of the button that was clicked

_Private Sub PerformSetupMenuAction_
- The setup menu was clicked, perform the button's action.
- Button: the index of the button that was clicked

_Private Sub PerformGameMenuAction_
- The Game menu was clicked, perform the button's action.
- Button: the index of the button that was clicked

-----------------------------------------------------------------------
**UtilityFunctions.VB**
- This includes a number of utility methods for drawing and interacting with the Mouse.

_Public Function IsMouseInRectangle_
- Determines if the mouse is in a given rectangle.
- X: the x location to check
- Y: the y location to check
- Width: the width to check
- Height: the height to check
- Returns true if the mouse is in the area checked

_Public Sub DrawField_
- Draws a large field using the grid and the indicated player's ships.
- Grid: the grid to draw
- ThePlayer: the players ships to show
- ShowShips: indicates if the ships should be shown

_Public Sub DrawSmallField_
- Draws a small field, showing the attacks made and the locations of the player's ships
- Grid: the grid to show
- ThePlayer: the player to show the ships of

_Private Sub DrawCustomField_
- Draws the player's grid and ships.
- grid: the grid to show
- thePlayer: the player to show the ships of
- small: true if the small grid is shown
- showShips: true if ships are to be shown
- left: the left side of the grid
- top: the top of the grid
- width: the width of the grid
- height: the height of the grid
- cellWidth: the width of each cell
- cellHeight: the height of each cell
- cellGap: the gap between the cells

_Public Property Message_
- The message to display
- Value: The message to display
- Returns the message to display

_Public Sub DrawMessage_
- Draws the message to the screen

_Public Sub DrawBackground_
- Draws the background for the current state of the game