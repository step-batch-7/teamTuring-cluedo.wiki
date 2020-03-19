## Properties
1. `players` _is an array of objects._

    Each object contains these details of the player.\
    a.  `id` _is a number which is the id of the player._\
    b.  `name` _is a string which is the name of the player._\
    c.  `character` _is a string which is the character for which they have assigned to._\
    d.  `position` _is a string which is the current position of the player on the dice._\
    e.  `cards` _is an array which consists of all the cards they have_.

2. `diceValue` _is an array that consists of the value of each dice_. 
3. `confidential` _is an array of which contains the correct crime combination includes room, weapon, and murderer_.
4. `activityLog` _is an array of strings contains all the activities in reverse chronological order_.
5. `totalPlayers` _is a number which contains total no of players for that game_.
6. `currentPlayerId` _is an id number of the current player who is playing the game or whose turn it is_.
7. `diceRollable` _is a boolean value which contains can roll the dice or not_.
8. `hasDistributed` _is a boolean value which contains are all cards are distributed among the players or not_.

## methods
1. `nextPlayerId` _is a getter which gives id for next player based on previous player id_.
2. `addPlayer` _is a method which takes the player name and makes new player object and adds him/her to its players array_.
