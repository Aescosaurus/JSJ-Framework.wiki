AJAX Framework File
> This file facilitates the use of AJAX to send and retrieve information from servers.  An important note is it usually will not work when opened locally(the address starts with C:\ or File:/// usually).

Methods
* bool Send( string url,string method = "GET" );
  * Sends an AJAX request to the url with the specified method.
  * Returns true if successful, false if not successful.
  * If expecting data from the webpage, use Response() to retrieve.
  * Example: ajax.Send( "http://ayyy.000webhostapp.com/RFTD/Stats?score=5","GET" );
* string Response();
  * Retrieves the data gotten from a Send() request.
  * Returns the data as a string.
  * Example: player.SetPos( parseInt( ajax.Response() ) );