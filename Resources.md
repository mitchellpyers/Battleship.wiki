# Resources
## Animations
* splash.txt - Contains the splash and explosion animations
* startup.txt - Contains the SwinGame splash screen animation

## Bundles
* FileDialog.txt - ?
* splash.txt - Loads all of the resources used by the splash screen

## Fonts
* arial.ttf - Arial text font
* cour.ttf - Cour text font
* ffaccess.ttf - FF access text font
* maven_pro_regular.ttf - Maven pro regular text font

## Images
* deploy.jpg - The deployment screen for Battleships
* deploy_button_hl.png - Highlights the selected Battleship
* deploy_dir_button_horiz.png - Horizontal Battleship deployment movement
* deploy_dir_button_vert.png - Vertical Battleship deployment movement
* deploy_play_button.png - Button for starting the Game
* deploy_randomize_button.png - Button for randomising Battleship placement
* discover.jpg - The main game screen
* explosion.png - A series of images for the explosion of a Battleship
* fdFile.png - File Image
* fdFolder.png - Folder Image
* FileDialog_Active.png - Active File explorer menu
* FileDialog_Background.png - File explorer background
* FileDialog_Inactive.png - Out of focus File explorer menu
* FileDialog_Scroll.png - File dialogue locator 
* FileDialog_ScrollSmall.png - Smaller File dialogue locator
* loader_empty.png - Empty game loading bar
* loader_full.png - Full game loading bar
* main_page.jpg - Battleships Main page
* ship_deploy_horiz_1.png - 1x1 ship Horizontal image
* ship_deploy_vert_1.png - 1x1 ship Vertical image
* ship_deploy_horiz_2.png - 2x2 ship Horizontal image
* ship_deploy_vert_2.png - 2x2 ship Vertical image
* ship_deploy_horiz_3.png - 3x3 ship Horizontal image
* ship_deploy_vert_3.png - 3x3 ship Vertical image
* ship_deploy_horiz_4.png - 4x4 ship Horizontal image
* ship_deploy_vert_4.png - 4x4 ship Vertical image
* ship_deploy_horiz_5.png - 5x5 ship Horizontal image
* ship_deploy_vert_5.png - 5x5 ship Vertical image
* splash.png - Water splash animation
* SplashBack.png - SwinGame background splash
* Swinburne.jpg - Swinburne Logo
* SwinGameAni.jpg - SwinGame animation
* SwinGameAni.png - Swingame animation

## Panels
* FileDialog.txt - ?

## Sounds
* error.wav - Error sound effect
* hit.wav - Ship hit sound effect
* horrordrone.mp3 - Horror drone sound effect (probably not needed)
* lose.wav - You lose sound effect (possibly not used at the moment)
* sink.wav - Ship sinking sound effect
* SwinGameStart.ogg - Does not appear to work
* SwinGameStart.wav - SwinGame start sound effect
* watershot.wav - Shot missed sound effect
* winner.wav - Winner sound effect (possibly not used at the moment)

# Source Code
## src
* DeploymentController.vb - Controls the players actions during the deployment phase
* DiscoveryController.vb - Handles the battle phase
* EndingGameController.vb - Responsible for managing the interactions at the end of a game
* GameController.vb - Responsible for controlling the game, managing user input, and displaying the current state of the game
* GameLogic.vb - Opens the game window, loads resources, runs the game loop, and then frees resources to end the program
* GameResources.vb - Responsible for loading all resources used by the game, running the SwinGame intro, and freeing all resources
* GameState.vb - The GameStates represent the state of Battleships game play. Used to control the actions and view displayed to the player
* HighScoreController.vb - Controls displaying and collecting high score data, and saving the data to a file
* MenuController.vb - Handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and settings menu.
* UtilityFunctions.vb - Includes a number of utility methods for drawing and interacting with the mouse

## src > Model
* AIHardPlayer.vb - Contains the code for the 'Hard' AI player difficulty
* AIMediumPlayer.vb - Contains the code for the 'Medium' AI player difficulty
* AIOption.vb - Contains an enum describing the different AI difficulty levels
* AIPlayer.vb - Contains the code for the 'Easy' AI player difficulty
* AttackResult.vb - Gives the result after a shot has been made
* BattleShipsGame.vb - Controls a large part of the game. Adds both players to the game and makes sure that all ships are deployed before starting the game. Allows players to shoot and swap turns between player. Also checks if players are destroyed.
* Direction.vb - Contains an enum describing the directions the ship can be oriented
* ISeaGrid.vb - Defines the read only interface of a Grid. Allows each player to see and attack their opponents grid
* Player.vb - Contains the code for the player
* ResultOfAttack.vb - Contains an enum describing the results from each attack
* SeaGrid.vb - Controls the code for the Grid on which the ships are deployed
* SeaGridAdapter.vb - Allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
* Ship.vb - Contains all the code for the details about the ships
* ShipName.vb - Contains an enum describing the different ship names
* Tile.vb - Contains the code for the individual grid tiles
* TileView.vb - Contains an enum describing the values that are visible for a given tile