Keyboard Framework File
> This is used for detecting which keys are pressed.

Methods
* void Init();
  * Used to set up the key listener, only used by Main.js.
* bool KeyDown( int keyCode );
  * Checks if the specified key is currently pressed.
  * Returns true if so, false if not.
  * Example: if( kbd.KeyDown( 65 ) ) { player.MovePos( -1,0 ); }
* bool KeyUp( int keyCode );
  * Checks if a key is currently not pressed.
  * Returns true if not pressed, false if pressed.
  * Example: started = kbd.KeyUp( 13 );
* bool CharDown( char character );
  * Same as above using a character instead of a keycode.
  * Example: if( kbd.CharDown( 'W' ) ) { jumping = true; }
* bool CharUp( char character );
  * Same as above but using the character instead of keycode.
  * Example: if( kbd.CharUp( 'F' ) ) { player.TargetingEnemy( false ); }