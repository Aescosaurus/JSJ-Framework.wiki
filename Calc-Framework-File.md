Calc Framework File
> This file provides methods related to calculations and math.

Methods
* double FindAngle( int x0,int y0,int x1,int y1 );
  * This calculates the angle of a line from (x0, y0) to (x1, y1 ).
  * Returns a double of that angle in degrees.
  * Example: enemyBullet.rot = calc.FindAngle( pos.x,pos.y,player.Pos().x,player.Pos().y );
* double FindDist( int x0,int y0,int x1,int y1 );
  * Calculates the distance from (x0, y0) to (x1, y1).
  * Returns that distance as a double.
  * Example: var distanceTraveled = calc.FindDist( X_ORIG,Y_ORIG,pos.x,pos.y );
* bool HitTest( int x0,int y0,int w0,int h0,int x1,int y1,int w1,int h1 );
  * Detects if two rectangles are colliding.
  * Returns true if so, false if not.
  * Example: dead = calc.HitTest( pos.x,pos.y,WIDTH,HEIGHT,es[i].Pos().x,es[i].Pos().y,es[i].Pos().w,es[i].Pos().h );
* int Random( int min,int max );
  * Calculates a random integer between the two provided values.
  * Returns an integer.
  * Example: bullets[i].DamageIs( calc.Random( MIN_DMG,MAX_DMG ) );