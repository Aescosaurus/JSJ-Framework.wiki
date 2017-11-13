Main Script File
> This is where some actual coding will go, a lot if you're going for the procedural approach.

* "Create variables here"
  * Use this to initialize timers, classes, etc.
  * Altering the framework file constructing might be bad.  Be careful if you do that.
* Init Method:
  * Call the initialization methods of classes, initialize arrays, etc here.
  * Make sure not to declare variables here, as they will go out of scope.
  * Altering the Inits of framework files might have unexpected side effects.  Make sure you know what you're doing before changing them.
* Update Method:
  * This is called every frame prior to drawing.
  * Use this to increment/decrement timers, update objects, etc.
  * No drawing code in here, it will get drawn over in Draw().
* Draw Method:
  * Called once per frame after Update().
  * Basically only draw things here.
  * Try to keep updating in here to a minimum.