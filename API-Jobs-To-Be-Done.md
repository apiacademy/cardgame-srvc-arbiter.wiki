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

## 3. List All Games And Filter by State

## 4. Join A Game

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