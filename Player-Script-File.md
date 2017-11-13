Player Script File
> This is an example file for the framework.  It is used to show how some basic framework functions are used.  It can also jump start game development quickly for game jams or quick prototypes.

* Constructor:
  * This is where you define variables, public and private methods.
  * I usually use the order of private methods, variables, then public methods.  This ensures variables can use private methods to initialize, and public methods can use variables such as counters to increment or images to draw.
* Init Method:
  * Sets the object's position to the middle(ish) of the screen.
  * Not always extremely useful because most things can be passed to the constructor, but it is there.
* Update Method:
  * Sets the position to the mouse position.
  * This is called every frame, so it follows the mouse.
  * Update methods are where I put the bulk of the logic such as counters, hit testing, etc.
* Draw Method:
  * This is where the object is drawn to the screen.
  * The method is also called every frame, probably after Update.
  * The DrawRect call draws the object to the screen with proper centering.  Note that for accurate hit detection, you should be careful using this kind of draw call.
  * Sometimes logic can go in these, such as drawing based on a variable, but I don't do that too often.