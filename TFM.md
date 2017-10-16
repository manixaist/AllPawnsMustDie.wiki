## How To Chess With AllPawnsMustDie

### Introduction
Launch the app.  Either you downloaded a released binary or you cloned and compiled the code locally.  It will look pretty minimal on open.

![](https://raw.githubusercontent.com/wiki/manixaist/AllPawnsMustDie/images/TFM_app_firstopen.png)




### Menu

Available menu items, sorted by top-level menu name.

#### File

* ##### New Game
  Provided you've loaded an engine (see below), this will open the NewGame form and allow you to choose which color you wish to play as, as well as the time limit for the engine.

![](https://raw.githubusercontent.com/wiki/manixaist/AllPawnsMustDie/images/TFM_app_newgame.png)

* ##### Self Play
  Just like **New Game**, except you won't pick a color, since you aren't playing.

![](https://raw.githubusercontent.com/wiki/manixaist/AllPawnsMustDie/images/TFM_app_selfplay.png)

* ##### New Position...
Just like **New Game**, except you need to provide a starting position represented by a FEN.

![](https://raw.githubusercontent.com/wiki/manixaist/AllPawnsMustDie/images/TFM_app_newposition.png)

* ##### Load Engine...
  This is required before you can do much of anything useful.  This will open a standard FileOpen form and you should select the UCI-implementing engine executable of your choice (e.g. f:\engines\stockfish8.exe).

![](https://raw.githubusercontent.com/wiki/manixaist/AllPawnsMustDie/images/TFM_app_loadengine.png)

* ##### Self Exit
  This will close the application, but you probably guessed that.


#### Edit
* ##### Show FEN
  Displays the current position of the board (and game) as a FEN string.

![](https://raw.githubusercontent.com/wiki/manixaist/AllPawnsMustDie/images/TFM_app_showfen.png)

* ##### Undo last move
  Takes back the last player move (as well as the last engine move if it was made).  Cheater.

* ##### Options
  This is extremely limited at the moment, but you can attempt to lower the playing strength if the engine supports it.

#### Help
* ##### About
  Displays the About dialog form.  This contains useful information such as the build number and a link back to the github repository.

### Additional Languages
With apologies....
* ##### de-DE
