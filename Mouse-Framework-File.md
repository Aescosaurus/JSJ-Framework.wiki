Mouse Framework File
> Detects mouse pressing and position on screen.

Methods
* void Init( CanvasRenderingContext2D canvas );
  * Used once by Main.js to set up mouse listeners.
* Object Pos();
  * Used to check mouse position.
  * Returns the mouse's position on screen as an object.
  * Example: player.MoveTowards( ms.Pos().x,ms.Pos().y );
* bool IsDown();
  * Checks if the mouse is currently being pressed.
  * Returns true if so, false if not.
  * Example: if( ms.IsDown() ) { target.Dest(); }