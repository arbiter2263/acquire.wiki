# USE CASE 1
## USE CASE 1.1-1.2
	GIVEN The user has a working version of the game 
	WHEN The user starts the aplication
	THEN The system launches the title screen
## USE CASE 1.3-1.4
	GIVEN 3 players
	WHEN user enters 3 players
	THEN system sets up game for 3 players
	
	GIVEN 2 players
	WHEN user enters 99 players
	THEN system tells user that that number is invalid and defaults back to 2 players
## USE CASE 1.5-1.6
	GIVEN The game has loaded 3 players into the game 
	WHEN Player 1 enters his/her name 
	THEN The system accepts the name and asks for player 2's name 
## USE CASE 1.7-1.8
	GIVEN PLayer names have been added
	WHEN The player selects 'easy' mode
	THEN The game is created with the easy ruleset
	
	GIVEN PLayer names have been added 
	WHEN The player selects 'hard' mode
	THEN The game is created with the hard ruleset
# USE CASE 2
	GIVEN The game has been created and launched
	WHEN The player plays a tile in a valid location
	THEN The system plays the tile to the board, in the correct location 
	
	GIVEN The game has been created and launched 
	WHEN The player plays a tile in an invalid location 
	THEN The systems informs the user that that tile cannot be played there
## USE CASE 2a
	GIVEN A player plays a tile to a valid location 
	WHEN A tile is played that would expand an existing corporation
	THEN The system expands the corporation and increments stock values
## USE CASE 2b
### USE CASE 2b.1-2b.2
	GIVEN A player plays a tile to a valid location
	WHEN A tile is played that would found a corporation 
	THEN The system forms a new corporation and asks the player to select a name
### USE CASE 2b.3-2b.4	
	GIVEN A player has just formed a corporation
	WHEN The player selects a name from the list 
	THEN The system confirms the name, assigns it to the new corporation, and removes the name from the list 
## USE CASE 2c
### USE CASE 2c.1-2c.2
	GIVEN A player plays a tile to a valid location 
	WHEN A tile is played that would merge two or more corporations or different sizes
	THEN The corporations are merged correctly
	
	GIVEN A player plays a tile to a valid location 
	WHEN A tile is played that would merge two or more corporations of the same size
	THEN The user is asked which corporation will survive, then the system merges them correctly
### USE CASE 2c.3-2c.4
	GIVEN A merger takes place with corporations of the same size 
	WHEN The user selects which corporation will survie
	THEN The other corporations(s) are marked as defunct and processed
### USE CASE 2c.5-2c.6
	GIVEN A player has stock in a corporation
	WHEN A merger has taken place and which corporation(s) is going defunct is decided
	THEN The player is able to sell, hold, or trade their defunct stock
# USE CASE 3
## USE CASE 3.1-3.2
	GIVEN A player has no unplayable tiles
	WHEN A player's turn has ended 
	THEN The system gives the user a random tile from the remaining stock
	
	GIVEN A player has at least one unplayable tile
	WHEN A player's turn has ended 
	THEN The system asks the user if they want to discard the tiles, then gives the player new tiles equal to the number of tiles discarded + 1
# USE CASE 4:
	GIVEN player has $2000
	WHEN they choose to purchase stock for $500
	THEN stock is added to player stock count, monetary balance reduced by $500

	GIVEN player has $200
	WHEN they choose to purchase stock for $500
	THEN the transaction is rejected

# USE CASE 5:
	GIVEN player meets the criteria to end the game
	WHEN player ends the game
	THEN game is ended, leaderboard is calculated and output

	GIVEN player doesn't meet the criteria to end the game
	WHEN player tries to end the game
	THEN end game button isn't displayed

# USE CASE 6:
	GIVEN no tip is currently displayed
	WHEN user chooses to get a tip
	THEN output pop-up with random tip

	GIVEN tip window is open
	WHEN player chooses to get a tip
	THEN tip in window is changed