START    
go to site    
enter name -> create a new player    
choose join a room or create a new room    

CREATE A NEW ROOM    
add a game button:    
	- create a game -> game = new Game(...)    
	- game.addPlayer(player) --> adds player to game.players    
	- game.setMaster(player)    


JOIN A ROOM    
join a room button:    
	- game.addPlayer(player)


PLACING MARKERS     
pick marker modal:    
	- player chooses marker -> player.pickmarker()

starting point buttons:    
	- choose start position -> player.placemarker() : space x,y, point index    
	- when marker placed disable that button.


GM STARTS GAME    
GM clicks start game button:    
	- deal cards to each player
	
TURNS    
angular message - your turn!    

while there turnOrderArray.length > 1 && count > 0 ...    
	- player chooses and rotates cards    
	- player places tile    
	- game.moveAllplayers    
		- - players.filter(border this space).forEach   
			- - while there is an untravelled neighbor, move.  
			- - if collide with other player, or end up on edge, kill player   
				- - - if player is killed, push cards to the deck			
	- if deck.length > 0 && this player is alive, push a card to this player    

DECK RUNS OUT    
assign player as dragon    
watch for cards to enter deck    
	- deal cards in turn order starting with dragon player    

GAME END    
all cards have been played - remaining players are winners    

players <= 1     
	if 1 - that player is winner    
	if 0 - no winner

NOT YOUR TURN    
able to rotate tiles    


... LEAVE A ROOM    
remove players     


FUTURE GOALS    
- rooms    
- invite players to room    
- public/private settings    
- create rooms    