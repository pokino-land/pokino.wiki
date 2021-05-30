## Goal of the game
In the game the goal is to catch the pokemon in the middle with a pokeball, by throwing it in the right direction with the correct amount of force. Everytime a player catches a pokemon he is rewarded with one point, and also the active player is changed. The first player to have five points wins the game. 

## Throwing the ball
The player can move a cursor circular around his virtual character. Pressing the left mouse buttons loads up the force meter for the ball. The force meter is displayed as a red bar next to the character. This force is then applied for a very short amount of time to the ball (like a delta distribution) to simulate for throwing or kicking the ball. There is a minimum amount of force always applied to the ball, and also a maximum force. 


## Config for the game
All meaningful settings for the game that influence the balancing, gameplay and difficulty of the game can be set in the config.json file in \pokino\frontend\pokino-app\src\app\model\render. 

## Behaviour of pokemons

Every pokemon has a slightly different behaviour, depending on the stats defined in the pokemon dataset. If the pokemon is of the type flying its y-coordinate is shifted upwards. The health points of a pokemon account for his speed, and its defend points for the movement radius.
