[Home Page](https://github.com/sharkbait24/PixelForts/wiki)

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
    1. **scene.isActive()**: This is true while the scene has objects that are still moving in it.  Update will stay in this state until all movement is resolved.  During this we also check to see if any players have died, and update the number of remaining players accordingly.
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
## Outline

**GMGLRenderer** Is the actual OpenGL renderer and maintains a "Model View Projection" matrix and camera so that the objects on the screen are rendered correctly even on different screen sizes.  The primary draw method onDraw that GameView calls is here, and it calls the RenderQueue to render everything it has.  Since the render mode is RENDER_WHEN_DIRTY, only objects in the RenderQueue, except when first created, will be drawn.  This also contains all of the shader code necessary to render the objects.

**RenderQueue** Is a simple Linear Linked List of Transform references.  When the GMGLRenderer calls DrawAll, the RenderQueue goes through every node and calls Draw on them.

**ObjectRenderer** Contains the generic rendering code and Draw function that will be used by all objects in the game.  This class is extended by each unique renderer type.

**RectangleRenderer** Currently the only shape with fully implemented render code, and thus the only object that can actually be drawn.

## Important Methods
**GMGLRenderer**
  * **onSurfaceCreated(...)**: Sets up the background color and loads / compiles the shaders, and sets up the rendering program.
  * **onDrawFrame()**: Called when requestRender() is called in GameView.  Calculates the projection matrix and then calls the RenderQueue's DrawAll
  * **static getGlProgram()**: Returns the glProgram that is used to draw all objects.
  * **static getRenderQueue()**: Returns the RenderQueue.

**RenderQueue**
  * **Add(Transform)**: Adds a reference to the transform into the list, which will then be drawn on the next draw frame.
  * **remove(Transform)**: Removes the reference to the transform, so that it will no longer be drawn.
  * **DrawAll()**: Calls draw on every transform in the list

**ObjectRenderer**
  * **setColor(float[])**: Sets the color to draw to red, green, blue, alpha values.
  * **buildVertices(...)**: Builds the vertex buffer used to draw the object.  Derived renderers, such as RectangleRenderer, will need to call this with the appropriate values.  Look at the RectangleRenderer for what to do.
  * **Draw(...)**: This builds every OpenGL ES 2.0 needs to draw the actual object.
    1. **mvpMatrix** is given by the RenderQueue in the Draw call
    2. **POINTS_PER_VERTEX** is pretty much always three since OpenGL wants to render 3D. (x, y, z)
    3. **glProgram** can be retrieved from GMGLRenderer
    4. **vertexStride** points per vertex times the byte size of each point
    5. **vertexCount** number of vertices
    6. **GL_TYPE** currently I only expect to support GLES20.GL_TRIANGLE_FAN (rectangles and circles later) or GLES20.GL_TRIANGLES (for triangles later).

**RectangleRenderer**
  * **setDimensions(...)**: Changes the coordinates used to build the vertices, do this before calling buildVertices.
  * **buildVertices()**: Calls ObjectRenderer's buildVertices.

#Movement and Physics
## Outline
**Transform** Is the basic entity for almost everything in the game.  It contains a centerX and centerY value to determine the object's location in the world.  There is a lot of methods and bloat on this class because of this sadly, but that will be changed later.  The transform handles passing all draw and collision check questions to the appropriate class.  Movement and "physics" are also performed in this class.  Since Rectangle, Fort (and later Triangle and circle) all derive from Transform, dynamic binding makes everything work.

**Collider** Is the base of the two current colliders and performs all of the collision detection.  This holds a general bounds values for quick collision checks, and then the hasCollision methods for exact checks.  Since the transform only looks at the base collider, any collider can be placed on any object.

**RectangleCollider** Performs collision checks against a height and width.

**CircleCollider** Performs collision checks against a radius.

## Important Methods
**Transform**
  * **setCollider(Collider)**: References an existing collider, and tells it to reference this transform.  Thus in any derived class, the setCollider needs to call this one or the collider wont work.
  * **Update()**: Applies gravity if needed and updates the center based on any applied forces.  This function is also performed in the derived classes to ensure that the renderer and collider are updated.
  * **SetCenter(x, y)**: Changes the center values but does not update the collider's bounds, or change the renderer's coordinates.  Thus this is becoming a deprecated function.
  * **Distance(...)**: Returns the distance between this transform and another (or an x, y point)
  * **setDimensions(...)**: Changes the derived object's dimensions and updates the renderer and collider dimensions.  Currently this is the best function to ensure that all dimensions are correct, but that will be changed in the future.
  * **hasCollision(Transform)**: Passes the collision check to the collider, if it exists, or returns false.  Thus a collider must be attached to a transform to do collision checking, even though rectangle and circle return bounds information.
  * **addRenderer()**: Adds the appropriate renderer for the class, so that it can be drawn
  * **Top(), Bottom(), Left(), Right()**: Calls the collider's version, if it exists, otherwise the rectangle and circle classes provide a generic answer.  Since these are used for general object placement, all objects derived from Transform must implement them.
  * **IsMoving()**: Used by the scene to determine if in needs to keep updating the object (only if the transform is in the active list).
  * **IsDead()**: Only used by the fort and projectile currently, and is used by the scene and GameView.

**Collider**
  * **Top(), Bottom(), Left(), Right()**: These are the bounds values that the collider calculates and stores.
  * **hasCollision(...)**: Performs the exact collision check, based on the type of colliders that are interacting.
  * **setBounds(...)**: Recalculates the bounds with the new values passed in, and where the transform's center currently is.  Thus this function behaves like setDimensions, which makes it mandatory until a proper update function is created.

**BoxCollider and CircleCollider**
  * **hasCollision(...)**: A different function for each possible pairing of colliders.
  * **setBounds(...)**: Attempts to set the bounds, even if is a different type, such as radius being given to a rectangle collider.

#Objects and Weapons
## Outline

**Rectangle** Is the main object currently in the game, and it holds its height and width.  Outside of that it mostly implements the setDimensions, buildVertices, and Draw functions from the Transform.

**Fort** Is the object that represents the players in the game.  They contain a health pool, which when depleted causes them to flag themselves dead.  The GameView, checks the IsDead when the scene is active to determine if any players died.  This object is actually rendered by 3 rectangle objects that the Fort has to keep track of.

**Land** Currently exists only in name, and will be filled out later when terrain destruction is implemented.

**Weapon** Is the only object to know where it exists but doesn't have a transform.  This has a crosshair to illustrate where it is aiming, and and can fire a weapon that direction.  Also contains a maxCharge variable that is multiplied against the unit vector to determine the force vector applied to the particle.

**Crosshair** Displays 5 rectangles to represent the crosshair and positions itself by a center position and a unit vector rotation relative to it.  This class also scales the size of the crosshair to give the user feedback as to how much charge they are placing on the weapon.  Because these rectangles exist only while the crosshair does, this class handles adding and removing of its rectangles from the RenderQueue.

**Projectile** Extends the Rectangle class but contains a CircleCollider.  The thought is that when I get support for texturing in, a circle texture with opacity would be used for the projectile.  This class only handles setting up its renderer and collider and then checking for collisions.  If this collides with something, it attempts to apply damage to it.  

## Important Functions

**Rectangle**
  * **addRenderer()**: Adds a RectangleRenderer to the object so it can be drawn.
  * **setDimensions(...)**: Modifies the width and height of the rectangle and updates the collider and renderers if they are attached.  Again for now this is essentially the update method, but that will change.
  * **Update()**: Currently just calls setDimensions, but later this will perform most of setDimension's functionality as it makes more sense.
  * **Draw(...)**: Calls the RectangleRenderer's draw if this rectangle has a renderer attached.
  * **Top(), Bottom(), Left(), Right()**: These bounds functions calculate off of the width and height if no collider exists, otherwise the collider's version is called.  Currently though, both the collider and this do the same calculation for bounds, but there is no collisions without a collider.

**Fort**
  * **setupFort(...)**: A truly horrible function that creates the 3 rectangles and their renderers that represent the fort and the single BoxCollider for collision detection for the fort.  This also sets the position and dimensions of the 3 rectangles.  This will be changed later to be more intuitive.
  * **setDimensions(...)**: Calls setupFort, to reposition and size everything and then has the collider setup its bounds.
  * **dealDamage(int)**: Should be called takeDamage, but decreases the health of the fort by the amount.  If the fort's health goes to 0, or below, the fort is set "dead".  That will be read by the GameView and the player will be removed from the game.
  * **Draw(...)**: Loops through the 3 rectangles and calls Draw on each one.

**Weapon**
  * **UnitX()**: Returns the x component of the unit vector in the direction the weapon is aiming, from its center.
  * **UnitY()**: Returns the y component of the unit vector.
  * **CenterX()**: Returns the x value of the center of the weapon.  This class tracks this without a transform, so it cannot be moved.
  * **CenterY()**: Returns the y value of the center of the weapon.
  * **aim(x, y)**: Calculates the unit vector pointing in the direction of x, y from the center of the weapon and places the crosshair there.  These x and y must be in world coordinates, which means if you are trying to use touch x and y they need to be converted.  Look in the touch event in the GameView for how to do this.
  * **charge(float percent)**: Adds a percentage of max charge to the charge field stored in the weapon.  This way we have a normalized way for charge to be generated in the game, even with different values.
  * **Projectile fire()**: Creates a new projectile and gives it an initial force in the direction the weapon is aiming.  The created projectile is returned, which in this case is in the GameView run() function and then the projectile is sent to the scene.  In the future I'll probably just have the weapon give this directly to the scene.

**Crosshair**
  * **Crosshair(...)**: The constructor handles creating all of the rectangles and setting their initial position, along with adding them to the RenderQueue.
  * **update(...)**: changes the crosshair's position by calculating new positions and calling update on each rectangle in the crosshair.
  * **showCharge(percent)**: scale the 4 outerLines as the percent increases to give the user a visual aid to how muchcharge they are generating.  In the future I will probably change these outer lines to triangles.
  * **destroy()**: Removes the rectangles from the RenderQueue.  This is necessary since the scene, which normally manages viewed objects, doesn't know about the crosshair.

#Player
## Outline

**Player** The base class for the Human, and eventually the computer, which has a name, fort and weapon. There is currently little functionality in this class and it mainly just holds the Fort and Weapon classes together.

**Human** This class is again a name only and contains no functionality currently.

## Important Functions
**Player**
  * **buildFort()**: Has the player instantiate a new fort.
  * **setWeapon(...)**: Sets the player's weapon to one that already exists.  This will eventually allow the player to select a weapon to create.
  * **destroyWeapon()**: Calls destroy on the weapon, removing the crosshair from the RenderQueue.

#Not Yet Supported

**Circle **, **Triangle**, and **TriangleRender** classes will eventually be implemented to include their own rendering code so that they can be used in game.  These also need to implement their own bounds updating for collision detection. 
