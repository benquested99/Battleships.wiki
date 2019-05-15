Everyone needs to contribute here.
-------------------------------------
Bug list:

* When you start the game all it says is "Getting ready to make a splash!" and it does nothing else
** Seems to be that the main menu isn't drawn??

> FIXED - resources folder wasn't replaced, now it is

* Also ships can't be placed vertically and the pressing the button to switch the orientation does nothing
-- Pressing the up or down key still convert the ship to vertical 

//NOT FIXED, pressing either of the orientation buttons just puts it to the left orientation and then does nothing. Turns out uncommenting the code and making it work did nothing to the functionality
> FIXED - The handler for the button press was putting the orientation to LeftRight instead of UpDown.

* Pressing any button also seems to be counted as a click on the board and will move ships 2 squares under the click
+
* When moving ships on the game setup screen the ship moves to a point 2 squares down from the actual click

> FIXED, in DeploymentController the equation for row in the DoDeployClick didn't take into account field_top, unlike how col accounted for field_left.

* There is no difference in the AI with difficulty levels

Note: With how the game works there's no way for anyone to click on tiles that have been clicked before, which was the main way of differentiating between hard and medium. That being the case they may need to be revised somewhat. But easy difficulty just defaults to AIHardPlayer, which needs to be fixed.

* When the AI destroys the player's Battleship, the text "AI has destroyed the enemy ship" is shown. Should read "AI has destroyed your ship".

* Code for Easy AI is missing from the code
* Pressing on a square that has already been shot won't take another shot but will increment the shot counter.

- Pressing orientation buttons doesn't do anything
>Fixed, in DeploymentController where the upkey or downkey now affect the left and right movement.

- Shots counter still increment when pressing on a square that's already been shot.
>Fixed, added an if statment so when a box has already been attacked the counter will not increase for attacking that same box.
