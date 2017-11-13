Audio Framework File
> This file makes playing audio a little bit easier.

Methods
* int LoadSound( string source );
  * Loads a sound to the sound list.
  * Returns that sounds' id to be used in conjunction with the PlaySound method.
  * Example: let playerHurt = sfx.LoadSound( "Audio/Player/Hurt.wav" );
* void PlaySound( int id );
  * Plays the sound with the specified id.
  * Id can be obtained from the LoadSound method.
  * Example: sfx.PlaySound( playerHurt );
* void StopAll();
  * Stops all sounds currently playing.
  * Example: sfx.StopAll();