# Jobs to be Done

## 1. Game State Inquiry (Safe)

- Input: 
    - GameID
    - PlayerID (one of the valid ones, serves auth)
- Output: 
    - GameID
    - opponentsLastMove
    - cards_lost
    - cards_requested
    - cards_gained
    - opponentsLastMove
    - Deck
    - cards left
    - Hands
    - # of cards that opponent has
    - my cards
    - Active Player
    - Game State
    - Time_since_last_move
    - Heartbeat (time since last heartbeat from both players)
    - Players
    - Books - per player, details
    - Winner (if game is ended)

## 2. Start Game

- Input
    - Game Label / Human-Friendly Name. One should be generated if none is provided
    - Player1 Name. [optional]. One will be generated, if none is provided
- Output
    - GameID: UUID
    - Player1_ID: UUID

## 3. List All Games And Filter by State

- Input
    - state [optional]
    - pagination controls [optional]
- Output
    - list of:
        - GameID
        - GameLabel
        - State

## 4. Join A Game
- Input
    - GameID
    - Player2 Name. [optional]. One will be generated, if none is provided
- Output
    - Acknowledgement

## 5. Game Action Log / History (Safe)

- Input:
    - GameID
    - PlayerID (one of the valid ones, serves auth)
- Output:
GameID
    - List of Moves:
    - PlayerID
    - Cards_Lost
    - Cards_Requested
    - Cards_Gained