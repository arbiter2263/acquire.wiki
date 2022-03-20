# Design Patterns

## Singleton patterns: 
Several classes/objects will be implemented as singletons.  The reasoning behind this is that we do not need several instances of certain objects such as the User Interface, gameboard, or the system.

## Façade pattern:
Implementing the façade pattern will keep the user interface from having unnecessary access to the data/logic on the backend.

## Chain of responsibility:
Chain of responsibility will be implemented to reduce coupling among the classes and avoid having classes with unnecessary methods.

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
![Implementation Class Diagram](images/ClassDiagram.png "Implementation Class Diagram")

# UI Design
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
