# Idea & Motivation
In this project, we implemented  a  simple  multiplayer  Pokémon  catching  game  in  order  to  use the public [Pokémon kaggle dataset](https://www.kaggle.com/abcsds/pokemon) in a playful environment. Building a real-time, interactive multi-user web-application came along with a set of interesting technical challenges like building streaming services via web-sockets between several frontend clients and the backend which is being deployed as a micro-service architecture in the cloud.


The following idea shows an initial draft from our early brainstorming sessions. Note: This is drawn on good old Microsoft paint! :sunglasses:
<p align="center">
  <img width="500" src="https://github.com/pokino-land/pokino/blob/main/wiki/first_idea.png">
</p>

# Application Design
## Usage Experience and Functionalities
- When a user enters the website he is presented the main screen where he is prompted to choose a nickname.\
- The user can only choose a name which is not taken yet.
- The user is able to view the leaderboard over all past games played.
- When he feels ready, he can press a "ready" button entering a waiting queue where he will be matched with other ready-to-go players.
- As soon as he is matched to an opponent, both players will enter a game-play screen.
- The game is turn-based and the player can throw Poké-balls to catch Pokémon which are walking or flying around.
- The wind from the current weather situation will affect the flying curve of the Pokéball additional to gravity.
- The game ends when a player has caught five Pokémon.
- Both players will switch back to the lobby - ready for the next duel.


## Services and Components
The application is set up as a micro-service architecture and sub-divided into front- and backend services. The _pokino-app_ frontend is not subdivided into several services and is implemented using the [Angular](https://angular.io/) framework. This decision is based on the fact that Angular is a popular full-fledged frontend framework backed by a large community and support. Furthermore, one team-member had substantial experience in using Angular while a second one was keen to learn more about it. The three backend services are implemented as [Java Spring Boot](https://spring.io/) applications. This framework is a popular choice for web backend systems and we were eager to learn more about it. It has excellent support for database integration via [Spring Data JPA](https://spring.io/projects/spring-data-jpa) as well as easy to setup REST endpoint capabilities using [Spring MVC](https://docs.spring.io/spring-framework/docs/current/reference/html/web.html). Furthermore it has good support for [websockets](https://de.wikipedia.org/wiki/WebSocket#:~:text=Das%20WebSocket%2DProtokoll%20ist%20ein,der%20auch%20WebSockets%20unterst%C3%BCtzt%2C%20herzustellen.) using the [STOMP](https://stomp.github.io/) protocol. 

<p align="center">
  <img width="700" src="https://github.com/pokino-land/pokino/blob/main/wiki/pokino-services.png">
</p>

## Technologies
### Core Technologies
<p align="center">
  <img width="600" src="https://github.com/pokino-land/pokino/blob/main/wiki/core_technologies.png">
</p>

### Auxiliary Technologies
<p align="center">
  <img width="600" src="https://github.com/pokino-land/pokino/blob/main/wiki/auxiliary_technologies.png">
</p>

# Source Code Structure
## Single- vs Multi-Repository Setup
We opted for a single-repository to facilitate development and the reviewing process. It is far more suitable for a project this size and has no drawbacks when it comes to implementing a micro-service architecture as long as the single services are well separated logically and structure-wise. 

## Code Directory Structure
To separate the front- and backend we put those into two separate top-level directories. The backend then holds sub-directories for each micro-service which are implemented as Spring Boot applications each. The micro-services and the backend only communicate via REST or websockets, so there is no coupling of code and each service can be deployed independently. Additional folders hold assets or documentation such as the api folder which holds the [OpenAPI](https://swagger.io/) specification for the communication between the micro-services.
```
├── api
├── assets
├── backend
│   ├── game
│   │   └── src
│   │       ├── main
│   │       └── test
│   ├── pokemon
│   │   └── src
│   │       ├── main
│   │       └── test
│   └── weather
│       └── src
│           ├── main
│           └── test
├── frontend
│   └── pokino-app
│       ├── e2e
│       ├── node_modules
│       └── src
└── wiki
```

# Tasks Scheduling
<p align="center">
  <img width="600" src="https://github.com/pokino-land/pokino/blob/main/wiki/kanban.png">
</p>

# Versioning
<p align="center">
  <img width="600" src="https://github.com/pokino-land/pokino/blob/main/wiki/branching_model.png">
</p>

# Pull Requests & Merging

# Documentation

# Deployability

# Tasting & Quality Checks