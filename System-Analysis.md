| Use Case 1:<br>1. User Starts application |                                                                                                                                |
|-------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
|                                           | 2. System responds by initializing game<br>prompts user for how many players                                                   |
| 3. User chooses number of players         |                                                                                                                                |
|                                           | 4. System checks for valid number of players<br>System prompts for player names.                                               |
| 5. User adds names of players             |                                                                                                                                |
|                                           | 6. System accepts names, prompts user for difficulty                                                                           |
| 7. User selects difficulty                |                                                                                                                                |
|                                           | 8. System applies correct difficulty settings<br>determines order users play in, deals out <br>appropriate stocks/money/tiles. |


| Use Case 2:<br>1. Player Chooses tile to place |                                                                                                                                                                                                                                      |
|------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                                                | 2. System checks if tile placement is valid. If <br>placement expands existing corporation, see 2a.<br>If placement founds a new corporation, see 2b.<br>If placement merges two or more corporations, see<br>2c. Move to use case 3 |


| Use Case 2a:<br>Tile placement expands existing<br>corporation |                                                                                                                                                         |
|----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
|                                                                | 1. System expands existing corporation by 1 tile,<br>modifying the minority/majority stock holder values<br>and cost of said corporation's stock values |


| Use Case 2b:<br>Tile placement founds corporation |                                                                               |
|---------------------------------------------------|-------------------------------------------------------------------------------|
|                                                   | 1. System forms new corporation, system prompts<br>user for corporation type. |
| 2. Player chooses corporation type                |                                                                               |
|                                                   | 3. System confirms formation of corporation.<br>Give user founder's stock.    |


| Use Case 2c:<br>Tile placement merges 2+<br>corporations   |                                                                                                                                                                                                                                                                                                          |
|------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                                                            | 1. System merges corporation per merge rules. IF<br>merge two corporations of the same size, prompt user<br>to choose which one takes over.                                                                                                                                                              |
| 2. (optional for IF case):<br>User chooses the corporation |                                                                                                                                                                                                                                                                                                          |
|                                                            | 3. System confirms merged corporation, returns defunct<br>corporation to list of unused corporations. System<br>determines majority/minority stock holders of defunct<br>corporation, does appropriate pay out.  System starts <br>hold/sell/trade options for all players starting with<br>merge maker. |
| 4. Players hold/sell/trade                                 |                                                                                                                                                                                                                                                                                                          |
|                                                            | 5. System checks for inputs from users, appropriately<br>holds/sells/trades for each player allowing each to do<br>any/all of these options until every player has had the<br>chance.                                                                                                                    |



| Use Case 3:<br>Drawing tile end of turn            |                                                                                                                                            |
|----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
|                                                    | 1. System checks if user has any unplayable tiles<br>allows user to discard                                                                |
| 2. Player chooses to discards <br>unplayable tiles |                                                                                                                                            |
|                                                    | 3. System discards unplayable tiles, system deals<br>fresh tiles equal to the number of discarded + 1<br>(which is the 1 to end the turn). |
       

| Use Case 4:<br>Buying stocks |                                                                                                                                                                                                                                                                           |
|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                              | 1. After user places a tile, system gives option to buy<br>up to 3 stocks.                                                                                                                                                                                                |
| 2. Player chooses option     |                                                                                                                                                                                                                                                                           |
|                              | 3. If player decides to not buy, exit, else check<br>that player has enough money and the stock is available<br>If all checks pass, player is given chosen stock, money<br>is take from player's wallet/bank.  Go back to option<br>one for a maximum of 3 stocks bought. |

| Use Case 5<br>Ending game                           |                                                                                                                                                                                                                                                                                                        |
|-----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                                                     | 1. System after each player's turn checks for end game<br>criteria, if criteria is met, current player is given <br>option to end game.                                                                                                                                                                |
| 2. Player can choose to<br>end game or keep playing |                                                                                                                                                                                                                                                                                                        |
|                                                     | 3. System checks for player choice, if chosen to ignore,<br>exit and continue game as normal.  If user decides to end<br>game, finish players turn. Majority/Minority bonuses get<br>paid out to all players. System checks each players worth<br>and player with the most is announced as the winner. |


| Use Case 6:<br>Tips/Tricks<br>1. User wants a tip<br>clicks/taps tip option |                                                                                                                                           |
|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
|                                                                             | 2. System responds by printing tip or trick from<br>the list of tips and tricks. This option is always<br>available during player's turn. |
| 3. Player closes tips menu                                                  |                                                                                                                                           |
|                                                                             | 4. System removes printed tip message.                                                                                                    |                                                                                                                