Graphics Framework File
> Use this for any drawing to the screen.

Methods
- void Init();
  - Initializes screen width and height.
  - Only used by Main.
- int LoadImage( url );
  - Stores an image and returns an id.
  - Used in conjunction with DrawImage.
  - Example: const imageL = gfx.LoadImage( "Images/Player/PlayerLeft.png" );
- void DrawImage( id,x = 0,y = 0,width = default,height = default );
  - Draws an image loaded with LoadImage.
  - Default width and height are that of the image.
  - Example: gfx.DrawImage( imageL,pos.x,pos.y );
- void DrawLine( x1,y1,x2,y2,size,color );
  - Draws a line from (x1, y1) to (x2, y2) with specified size and color.
  - Example: gfx.DrawLine( pos.x,pos.y,targetX,targetY,2,"#FA0" );
- void DrawCircle( x,y,size,color );
  - Draws a circle with a center at x and y, radius of size, and color specified.
  - Example: gfx.DrawCircle( bullets[i].Pos().x,bullets[i].Pos().y,BULLET_WIDTH,"#F00" );
- void DrawRect( x,y,width,height,color );
  - Draws a rectangle from (x, y) to (x + width, y + width) with color.
  - Example: gfx.DrawRect( pos.x,pos.y,width,height,"#0F0" );
- void DrawText( x,y,message,color );
  - Writes the message at (x, y) with color.
  - Example: gfx.DrawText( pos.x,pos.y + 10,hp,"#F35" );
- void Alpha( alpha );
  - Sets global transparency for drawing.
  - Example: gfx.Alpha( 0.45 );
- void SetSmoothing( willSmooth );
  - Enable or disable smoothing.
  - Disabling smoothing makes drawing enlarged pixel art look better.
  - Example: gfx.SetSmoothing( false );