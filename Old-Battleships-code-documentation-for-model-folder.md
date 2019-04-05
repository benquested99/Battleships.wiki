**AIHardPlayer.VB**
- AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.

_Protected Class Target_
- Target allows the AI to know more things, for example the source of a shot target

_Public ReadOnly Property ShotAt_
- The target shot at
- Value: The target shot at
- Returns the target shot at

_Public ReadOnly Property Source_
- The source that added this location as a target.
- Value: The source that added this location as a target.
- Returns the source that added this location as a target.

_Public ReadOnly Property SameRow_
- If source shot and shootat shot are on the same row then give a boolean true

_Public ReadOnly Property SameColumn()_
- If source shot and shootat shot are on the same column then give a boolean true

_Private Enum AIStates_
- Private enumarator for AI states. currently there are two states, the AI can be searching for a ship, or if it has found a ship it will target the same ship
- Searching: The AI is searching for its next target
- TargetingShip: The AI is trying to target a ship
- HittingShip: The AI is locked onto a ship

_Protected Overrides Sub GenerateCoords_
- GenerateCoords will call upon the right methods to generate the appropriate shooting coordinates
- Row: the row that will be shot at
- Col: the column that will be shot at

_Private Sub TargetCoords_
- TargetCoords is used when a ship has been hit and it will try and destroy this ship
- Row: row generated around the hit tile
- Col: column generated around the hit tile

_Private Sub SearchCoords_
- SearchCoords will randomly generate shots within the grid as long as its not hit that tile already
- Row: the generated row
- Col: the generated column

_Protected Overrides Sub ProcessShot_
- ProcessShot is able to process each shot that is made and call the right methods belonging to that shot. For example, if its a miss = do nothing, if it's a hit = process that hit location
- Row: The row that was shot at
- Col: The column that was shot at
- Result: The result from that hit

_Private Sub ProcessDestroy_
- ProcessDetroy is able to process the destroyed ships targets and remove _LastHit targets. It will also call RemoveShotsAround to remove targets that it was going to shoot at
- Row: The row that was shot at and destroyed
- Col: The column that was shot at and destroyed
- Ship: The ship that was shot at and destroyed

_Private Sub RemoveShotsAround_
- RemoveShotsAround will remove targets that belong to the destroyed ship by checking if the source of the targets belong to the destroyed ship. If they don't put them on a new stack. Then clear the targets stack and move all the targets that still need to be shot at back onto the targets stack

_Private Sub ProcessHit_
- ProcessHit gets the last hit location coordinates and will ask AddTarget to create targets around that location by calling the method four times each time with a new location around the last hit location. It will then set the state of the AI and if it's not Searching or targetingShip then start ReOrderTargets.

_Private Sub ReOrderTargets_
- ReOrderTargets will optimise the targeting by re-orderin the stack that the targets are in. By putting the most important targets at the top they are the ones that will be shot at first.

_Private Sub MoveToTopOfStack_
- oveToTopOfStack will re-order the stack by checkin the coordinates of each target. If they have the right column or row values it will be moved to the _Match stack else put it on the _NoMatch stack. Then move all the targets from the _NoMatch stack back on the _Targets stack, these will be at the bottom making them less important. The move all the targets from the _Match stack on the _Targets stack, these will be on the top and will there for be shot at first.
- Row: The row of the optimisation
- Col: The column of the optimisation

_Private Sub AddTarget_
- AddTarget will add the targets it will shoot onto a stack
- Row: The row of the targets locations
- Col: The column of the targets location

-------------------------------------------------------------------
**AIMediumPlayer.VB**
- The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship

_Private Enum AIStates_
- Private enumarator for AI states. currently there are two states, the AI can be searching for a ship, or if it has found a ship it will target the same ship

_Public ReadOnly Property ShotAt_
- The target shot at
- Value: The target shot at
- Returns the target shot at

_Protected Overrides Sub GenerateCoordinates_
- GenerateCoordinates should generate random shooting coordinates only when it has not found a ship, or has destroyed a ship and needs new shooting coordinates
- Row: The generated row
- Col: The generated column

_Private Sub TargetCoords_
- TargetCoords is used when a ship has been hit and it will try and destroy this ship
- Row: row generated around the hit tile
- Col: column generated around the hit tile

_Private Sub SearchCoords_
- SearchCoords will randomly generate shots within the grid as long as its not hit that tile already
- Row: the generated row
- Col: the generated column

_Protected Overrides Sub ProcessShot_
- ProcessShot will be called uppon when a ship is found. It will create a stack with targets it will try to hit. These targets will be around the tile that has been hit.
- Row: the row it needs to process
- Col: the column it needs to process
- Result: the result of the last shot (should be hit)

_Private Sub AddTarget_
- AddTarget will add the targets it will shoot onto a stack
- Row: the row of the targets location
- Col: the column of the targets location

-----------------------------------------------------
**AIOption.VB**
- The different AI levels.

_Public Enum AIOptions_
- Easy: Easy, total random shooting
- Medium: Medium, marks squares around hits
- Hard: As medium, but removes shots once it misses

-----------------------------------------------------
**AIPlayer.VB**
- The AIPlayer is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles

_Protected Class Location_
- Location can store the location of the last hit made by an AI Player. The use of which determines the difficulty.

_Public Property Row_
- The row of the shot
- Value: the row of the shot
- Returns the row of the shot

_Public Property Column_
- The column of the shot
- Value: the column of the shot
- Returns the column of the shot

_Public Sub New_
- Sets the last hit made to the local variables
- Row: the row of the location
- Col: the column of the location

_Public Shared Operator_
- Check if two locations are not equal
- This: Location 1
- Other: Location 2
- true if location 1 and location 2 are not at the same spot

_Protected MustOverride Sub GenerateCoords_
- Generate a valid row, column to shoot at
- Row: output the row for the next shot
- Col: output the column for the next shot

_Protected MustOverride Sub ProcessShot_
- The last shot had the following result. Child classes can use this to prepare for the next shot.
- Result: the result of the shot
- Row: the row shot
- Col: the column shot

_Public Overrides Function Attack_
- The AI takes its attacks until its go is over.
- Returns The result of the last attack

_Private Sub Delay_
- Wait a short period to simulate the think time

---------------------------------------------------
**AttackResult.VB**
- AttackResult gives the result after a shot has been made.

_Public ReadOnly Property Value_
- The result of the attack
- Value: The result of the attack
- Returns: The result of the attack

_Public ReadOnly Property Ship_
- The ship, if any, involved in this result
- Value: The ship, if any, involved in this result
- Returns the ship, if any, involved in this result

_Public ReadOnly Property Text_
- A textual description of the result.
- Value: A textual description of the result.
- Returns a textual description of the result.

_Public ReadOnly Property Row_
- The row where the attack occurred

_Public ReadOnly Property Column_
- The column where the attack occurred

_Public Sub New_
- Set the _Value to the PossibleAttack value
- Value: either hit, miss, destroyed, shot already

_Public Sub New_
- Set the _Value to the PossibleAttack value, and the _Ship to the ship
- Value: either hit, miss, destroyed, shot already
- Ship: The ship information

_Public Overrides Function ToString()_
- Displays the textual information about the attack
- Returns the textual information about the attack

-------------------------------------------------------------
**BattleShipsGame.VB**
- The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

_Public Class BattleShipsGame_
- The attack delegate type is used to send notifications of the end of an attack by a player or the AI.
- Sender: the game sending the notification
- Result: the result of the attack

_Public Sub AttackCompletedHandler_
- The AttackCompleted event is raised when an attack has completed.
- This is used by the UI to play sound effects etc.

_Public ReadOnly Property Player_
- The current player.
- Value: the current player.
- Returns the current player.
- This value will switch between the two players as they have their attacks

_Public Sub AddDeployedPlayer_
- AddDeployedPlayer adds both players and will make sure that the AI player deploys all ships

_Private Sub CompletedDeployment_
- Assigns each player the other's grid as the enemy grid. This allows each player to examine the details visible on the other's sea grid.

_Public Function Shoot_
- Shoot will swap between players and check if a player has been killed. It also allows the current player to hit on the enemy grid.
- Row: the row fired upon
- Col: the row fired upon
- Returns the result of the attack

---------------------------------------------------------
**Direction.VB**
- The direction the ship can be oriented.

_Public Enum Direction_
- LeftRight: The ship is oriented left/right
- UpDown: The ship is oriented up/down

--------------------------------------------------------
**ISeaGrid.VB**
- The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

_Public Interface ISeaGrid_
- Indicates that the grid has changed.

_ReadOnly Property Item_
- Provides access to the given row/column
- Row: the row to access
- Col: the column to access
- Value: what the player can see at that location
- Returns what the player can see at that location

_Function HitTile_
- Mark the indicated tile as shot.
- Row: the row of the tile
- Col: the column of the tile
- Returns the result of the attack

-------------------------------------------------------
**Player.VB**
- Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.

_Public Property Game_
- Returns the game that the player is part of.
- Value: the game
- Returns the game that the player is playing

_Public WriteOnly Property Enemy_
- Sets the grid of the enemy player
- Value: the enemy’s sea grid

_Public Property EnemyGrid_
- he EnemyGrid is a ISeaGrid because you shouldn't be allowed to see the enemies ships

_Public ReadOnly Property PlayerGrid_
- The PlayerGrid is just a normal SeaGrid where the players ships can be deployed and seen

_Public ReadOnly Property ReadyToDeploy_
- ReadyToDeploy returns true if all ships are deployed

_Public ReadOnly Property Ship_
- Returns the Player's ship with the given name.
- Name: the name of the ship
- Returns the ship with the indicated name
- The none ship returns nothing/null

_Public ReadOnly Property Shots_
- he number of shots the player has made
- Value: shots taken
- Returns the number of shots

_Public ReadOnly Property Missed_
- Total number of shots that missed
- Value: miss count
- Returns the number of shots that have missed ships

_Public Function GetShipEnumerator_
- Makes it possible to enumerate over the ships the player has.
- Returns a ship enumerator

_Public Function GetEnumerator_
- Makes it possible to enumerate over the ships the player has.
- Returns a ship enumerator

_Public Overridable Function Attack_
- Virtual Attack allows the player to shoot

_Friend Function Shoot_
- Shoot at a given row/column
- Row: the row to attack
- Col: the column to attack
- Returns the result of the attack

----------------------------------------------------------------
**ResultOfAttack.VB**
- The result of an attack.

_Public Enum ResultOfAttack_
- Hit: The player hit something
- Missed: The player missed
- Destroyed: The player destroyed a ship
- ShotAlready: That location was already shot.
- GameOver: The player killed all of the opponents ships

-----------------------------------------------------------------
**SeaGrid.VB**
- The SeaGrid is the grid upon which the ships are deployed.
- The grid is viewable via the ISeaGrid interface as a read only grid. This can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.

_Public ReadOnly Property Width_
- The width of the sea grid.
- Value: the width of the sea grid.
- Returns the width of the sea grid.

_Public ReadOnly Property Height_
- The height of the sea grid
- Value: the height of the sea grid
- Returns the height of the sea grid

_Public ReadOnly Property ShipsKilled_
- ShipsKilled returns the number of ships killed

_Public ReadOnly Property Item_
- Show the tile view
- X: x coordinate of the tile
- Y: y coordinate of the tile

_Public ReadOnly Property AllDeployed_
- AllDeployed checks if all the ships are deployed

_Public Sub New_
- SeaGrid constructor, a seagrid has a number of tiles stored in an array

_Public Sub MoveShip_
- MoveShips allows for ships to be placed on the seagrid
- Row: the row selected
- Col: the column selected
- Ship: the ship selected
- Direction: the direction the ship is going

_Public Sub AddShip_
- AddShip add a ship to the SeaGrid
- Row: row coordinate
- Col: column coordinate
- Direction: the direction of the ship
- NewShip: the ship

_Public Function HitTile_
- HitTile hits a tile at a row/col, and whatever tile has been hit, a result will be displayed.
- Row: the row at which is being shot
- Col: the column at which is being shot
- Returns an attackresult (hit, miss, sunk, shotalready)

----------------------------------------------------------------
**SeaGridAdapter.VB**
- The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

_Public Sub New_
- Create the SeaGridAdapter, with the grid, and it will allow it to be changed
- Grid: the grid that needs to be adapted

_Private Sub MyGrid_Changed_
- MyGrid_Changed causes the grid to be redrawn by raising a changed event
- Sender: the object that caused the change
- E: what needs to be redrawn

----------------------------------------------------------------
**Ship.VB**
- A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.
- Deployment information is supplied to allow ships to be drawn.

_Public ReadOnly Property Name_
- The type of ship
- Value: the type of ship
- Returns the type of ship

_Public ReadOnly Property Size_
- The number of cells that this ship occupies.
- Value: the number of cells that this ship occupies.
- Returns the number of cells that this ship occupies.

_Public ReadOnly Property Hits_
- The number of hits that the ship has taken.
- Value: the number of hits that the ship has taken.
- Returns the number of hits that the ship has taken.
- When this equals Size the ship is sunk

_Public ReadOnly Property Row_
- The row location of the ship
- The topmost location of the ship
- Returns the row location of the ship

_Public Sub AddTile_
- Add tile adds the ship tile
- Tile: one of the tiles the ship is on

_Public Sub Remove_
- Remove clears the tile back to a sea tile

_Public ReadOnly Property IsDeployed_
- IsDeployed returns if the ships is deployed, if its deplyed it has more than 0 tiles

_Friend Sub Deployed_
- Record that the ship is now deployed.
- Direction
- Row
- Col

----------------------------------------------------------
**ShipName.VB**
- The names of all of the ships in the game

------------------------------------------------------------
**Tile.VB**
- Tile knows its location on the grid, if it is a ship and if it has been shot before

_Public Property Shot_
- Has the tile been shot?
- Value: indicate if the tile has been shot
- Returns true if the tile was shot

_Public ReadOnly Property Row_
- The row of the tile in the grid
- Value: the row index of the tile in the grid
- Returns the row index of the tile

_Public ReadOnly Property Column_
- The column of the tile in the grid
- Value: the column of the tile in the grid
- Returns the column of the tile in the grid

_Public Property Ship_
- Ship allows for a tile to check if there is ship and add a ship to a tile

_Public Sub New_
- The tile constructor will know where it is on the grid, and if it’s a ship
- Row: the row on the grid
- Col: the column on the grid
- Ship: what ship it is

_Public Sub ClearShip_
- Clearship will remove the ship from the tile

_Public ReadOnly Property View_
- View is able to tell the grid what the tile is

_Friend Sub Shoot_
- Shoot allows a tile to be shot at, and if the tile has been hit before it will give an error

----------------------------------------------------------------
**TileView.VB**
- The values that are visable for a given tile.

_Public Enum TileView_
- Sea: the viewer can see sea (may be masking a ship if viewed via a sea adapter)
- Miss: The viewer knows that site was attacked but nothing was hit
- Ship: The viewer can see a ship at this site
- Hit: The viewer knows that the site was attacked and something was hit