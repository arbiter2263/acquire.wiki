# Design Patterns

## Singleton patterns: 
Several classes/objects will be implemented as singletons.  This is done since there are some objects - such as the Gameboard, and System - that will only ever need a single instance. Furthermore, having multiple instance of these classes could lead to a loss of data integrity, so implementing them as singletons will help prevent this.

## Façade pattern:
Implementing the façade pattern will keep the user interface from having unnecessary access to both the data and logic on the back-end and help to ensure data integrity.

## Chain of responsibility:
The Chain of Responsibility pattern is implemented to reduce coupling among all classes and to avoid having classes with unnecessary methods. This will also help with the ease of actual class implementation and more efficient programming.

# Sequence Diagrams
### Use Case 1
![Use Case 1](images/SequenceDiagramUseCase1.png "Use Case 1")
### Use Case 2 : Placed Tile
![Use Case 2 : Placed Tile](images/SequenceDiagramUseCase2_PlacedTile.png "Use Case 2 : Placed Tile")
### Use Case 2 : Tile Formed Nothing
![Use Case 2 : Tile Formed Nothing](images/SequenceDiagramUseCase2_TileFormedNothing.png "Use Case 2 : Tile Formed Nothing")
### Use Case 2 : Corporation Formed
![Use Case 2 : Corporation Formed](images/SequenceDiagramUseCase2_CorpFormed.png "Use Case 2 : Corporation Formed")
### Use Case 2 : Corporation Expanded
![Use Case 2 : Corporation Expanded](images/SequenceDiagramUseCase2_CorpExpanded.png "Use Case 2 : Corporation Expanded")
### Use Case 2 : Merger
![Use Case 2 : Merger](images/SequenceDiagramUseCase2_Merger.png "Use Case 2 : Merger")
### Use Case 2 : Hold Buy Trade
![Use Case 2 : Hold Buy Trade](images/SequenceDiagramUseCase2_HoldBuyTrade.png "Use Case 2 : Hold Buy Trade")
### Use Case 3
![Use Case 3](images/SequenceDiagramUseCase3.png "Use Case 3")
### Use Case 4
![Use Case 4](images/SequenceDiagramUseCase4.png "Use Case 4")
### Use Case 5
![Use Case 5](images/SequenceDiagramUseCase5.png "Use Case 5")
### Use Case 6
![Use Case 6](images/SequenceDiagramUseCase6.png "Use Case 6")

# Implementation Class Diagram
![Implementation Class Diagram](images/ClassDiagramV2.png "Implementation Class Diagram")

# UI Design
## Design Patterns
### Balance
Elements on each screen are placed at symmetrical points and pages tend to mirror their other side.

### Proportion
Elements of the main focus on each page tend to be larger than the accompanying, less 'important' elements.

### Repetition
The color scheme and symbol layout is consistent throughout all screens.
 
### Whitespace
All pages follow a minimalistic approach and most have a fair amount of whitespace, to ensure uncluttered, easy-to-parse screens.

## Wireframes
### Main Screen
![Main Screen](images/UI/UI_MainScreen.png "Main Screen")
### Setup Game
![Setup Game](images/UI/UI_SetupGame.png "Setup Game")
### First Player Determined
![First Player Determined](images/UI/UI_FirstPlayerDetermined.png "Buy Stocks")
### Your Turn
![Your Turn](images/UI/UI_YourTurn.png "Your Turn")
### Gameboard
![Gameboard](images/UI/UI_Gameboard.png "Gameboard")
### Merger Tie
![Merger Tie](images/UI/UI_MergerTie.png "Merger Tie")
### Merger Tie Confirmation
![Merger Tie Confirmation](images/UI/UI_MergerTieConfirmation.png "Merger Tie Confirmation")
### Sell Trade Hold
![Sell Trade Hold](images/UI/UI_SellTradeHold.png "Sell Trade Hold")
### Sell Window
![Sell Window](images/UI/UI_SellWindow.png "Sell Window")
### Trade Window
![Trade Window](images/UI/UI_TradeWindow.png "Trade Window")
### Hold Window
![Hold Window](images/UI/UI_HoldWindow.png "Hold Window")
### Buy Stocks
![Buy Stocks](images/UI/UI_BuyStocks.png "Buy Stocks")
### Owned Stocks
![Owned Stocks](images/UI/UI_OwnedStocks.png "Owned Stocks")
### Help Screen
![Help](images/UI/UI_Help.png "Help Screen")
### Hint Screen
![Hint](images/UI/UI_Hint.png "Hint Screen")
### Other Players' Stats
![Other Player's Stats](images/UI/UI_OtherPlayersStats.png "Other Players' Stats")
