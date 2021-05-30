Overview on ports used throughout the pokino micro-services.

## Rendering
The rendering of the game is done using threejs, a javascript library for webgl. All components of the game are stored as seperate classes in the model folder in the frontend. 

- PokinoScene

managing of all scene objects, day/night cyclus, setup of camera matrix, background texture
- player

rendering of the player, input handling, handling of ball object
- enemy

rendering of enemy pokemon, movement pattern for enemy, collision handling
- ball

rendering of ball object
- physics

collision detection, simulation of physics with euler explicit integration scheme 
- apiHandler

handling of api calls to backend for random pokemon, random weather

![architecture](https://github.com/pokino-project/pokino/blob/main/wiki/render_architecture.png)
## Physics
To allow for a physical plausible movement of the ball we use newton mechanics. In newton mechanics a object only moves when a force is acting upon it. For the game we use gravity and wind as forces. The gravitational force on earth is -9.81 m/s, the force of the wind is queried through the backend and can vary. The different forces are then summed up and simulated. 

F_sum = ma (newtons second law)

This is a differential equation and can be solved for x to give the trajectory of the ball. In general there exists no analytical solution to this differential equation, so we use a numerical approach, using eulers explicit integration scheme. 

x_i+1 = x_i + h * v_i

v_i+1 = v_i + h * f / m;

h is the step size and gives how fine grained the simulation is, in expense for more computation. 

### Forces used in game
- F_gravity = -9.81
- F_wind, is queried through backend and can vary in strengh and direction
- F_player, when the player clicks the force strength depends on how long the click is

## Testing 
Every render class has its own spec.ts file for the karma unit tests. Currently there is only a very basic testing of fundamental class attributes.
