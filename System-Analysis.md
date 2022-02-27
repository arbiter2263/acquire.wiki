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
                                                                                                                       