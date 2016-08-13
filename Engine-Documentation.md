#Overview

The engine implements a very basic game loop that updates and requests OpenGL 2.0 rendering of the frame.  The game runs on essentially 3 threads.  The main Android UI thread that is run for user input, the OpenGL rendering thread and the GameView's thread run, which performs all of the updating and rendering requests.

#Core Game Loop
## Outline
**StartScreen** Is the first part of the application that is run and implements the start button, which starts the GameManager.

**GameManager** Is the the class that will receive alerts from Android, such as resume and pause and thus is responsible for telling the GameView's thread to start and stop.

**GameView** Extends GLSurfaceView, so it receives user's touch information, and implements Runnable, so it can be a thread.  This class also holds the players and manages their turns and when the game ends.  The run() method is the "gameLoop" calling update and requesting frame rendering.

**Scene**  Holds all of the objects in the game that need to be kept track of for collision detection.  Also handles the updating of objects that are moving in the world, such as projectiles.  The scene divides the screen up into regions and stores which objects are in which region to minimize the number of collision checks.  The scene also generates and keeps track of all of the land pieces.

**Regions**  An array of linear linked lists, that partition the screen horizontally and contain references to each land and fort in the scene that exist in that partition.

## Important Methods
**GameManager**
  * **onResume()**: Called by Android when the program is started, or resumed
  * **onPause()**: Called by Android when the program is put out of focus
  * **static getMetrics()**: Metrics allows you to get the screen pixel width/height which is necessary to translate touch input from pixels to world coordinates.

**GameView**
  * **gameStart()**: The very first gameplay logic that initializes the players and the scene.
  * **run()**: Loops while GameView's "playing" field is true and calls update and requestRender, which has GMGLRenderer call onDraw().  This loop also performs some basic fps limiting by calculating the time the thread runs and sleeping if greater than fpsCap.  This method should only ever be called from the gameLoop thread.
  * **update()**: Called until the game is over by run().  Checks if the game is over, otherwise runs in one of two states.
    1. **scene.isActive()**: This is true while the scene has objects that are still moving in it.  Update will stay in this state until all movement is resolved.
    2. **player turn**: Checks if this is the start of the player's turn, and sets up their weapon if it is.  The touch screen events also handled by GameView will be used to update the crosshair position, as well as change us into the charging weapon and firing states.  Once the weapon has been fired, we are moved to the next player, who's turn will start after the projectile, and any other movement is resolved by the scene.
  * **onTouchEvent(...)**: Called by Android when the user touches the screen and is used to determine where to aim the weapon and if we are charging/firing the weapon.
  * **pause()**: Called by onPause() in the GameManager and closes the gameLoop thread.
  * **resume()**: Called by onResume() in the GameManager and starts the gameLoop thread.

**Scene**
  * **Scene(Player[] Players)**: The scene's constructor builds the land and the player's forts and places them in the world.  The regions for collision detection are also generated.
  * **generateLand() and placePlayers()**: These build the land and fort objects and construct their placement with some simple random offsets.  These also place the created objects in their appropriate regions for collision detection.
  * **removeFort(Fort)**: Removes all collision detection references from the regions to this fort, and tells the RenderQueue to stop drawing it.
  * **addActive(Transform)**: Places an object in the active list, which the Scene uses to determine if there are moving objects.  If the object in the list is not moving, or dead, it will be removed after a single update.
  * **update()**: Goes through every Transform in the active list and calls its update and then checks if it has a collision with any fort or land in the scene.  It removes the object after if it is no longer moving, or dead.

#Rendering


GMGLRenderer

RenderQueue

#Movement and Physics

#Objects and Weapons

#Not Yet Supported

**Circle ** and **Triangle** classes will eventually be implemented to include their own rendering code so that they can be used in game.  These also need to implement their own bounds updating for collision detection. 
