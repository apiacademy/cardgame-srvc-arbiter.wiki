## Game Workflow

1. Player A visits game.example.com
2. Player A starts a game
    - is issued GameID + Player1_ID
    - game status becomes `waiting`
3. Player B visits game.example.com and requests list of games. Filters them by `waiting` status (these are ones they can join)
4. Player B decides to join game with GameID
    - is issued Player2_ID
    - game status becomes `active`
5. Player A gets to make first move as the creator of the game.
6. When one of the players wins the status of the game becomes `ended`

## Game Statuses

1. waiting
1. active
1. ended

## Notes

GameID and PlayerID are UUIDs and are used for primitive authentication.
