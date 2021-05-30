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
## Pull Request and Review process
TBD...

## CI/CD Pipeline
<p align="center">
  <img width="600" src="https://github.com/pokino-land/pokino/blob/main/wiki/ci_cd_pipeline.png">
</p>

# Documentation


# Deployability
## Running the Application
The whole application can be started on any system running Docker with one single command:
```
docker-compose up
```
This will pull the docker images from our public docker-hub repositories (in case they are not available locally yet) and start the application. When the source code is available, the images can be built easily using 
```
docker-compose build
```
## Deployment on Google Cloud Platform
Google Cloud Platform (GCP) offers several services to host and run container-based applications. We opted for the variant with most flexibility by renting a bare Ubuntu 18.04 instance on the Google Cloud Compute Engine. This means that we had to install docker on the virtual machine ourselves before being able to deploy our application. On the flip side we have full freedom over the machine and can set it up in any way we want and install any tools we desire. Every new user on GCP is being granted a 300$ budget for any service on GCP. We rented a relatively small VM with 2GB of memory and two skylake-based CPUs. By the end of the project we had 260$ left from our budget. Additional actions were required to whitelist the appropriate ports on the machine as well as granting access to all our team members and the service account for the continuous deployment pipeline. For more details on the continuous deployment pipeline, please see CI/CD Pipeline above.

# Testing & Quality Checks
## Frontend

## Backend
The backend uses the poular [junit5](https://junit.org/junit5/docs/current/user-guide/) testing framerwork. Functionality is being tested in (i) unit and (ii) integration tests. Unit tests usually cover single logical entities of code without any further dependencies while integration tests use mocking by means of the popular [mockito](https://site.mockito.org/) library. We use [jacoco](https://github.com/jacoco/jacoco) to generate code coverage reports for backend services.

## Code Coverage
As described in the CI/CD section, every service holds its own travis definition file. It is responsible to push the code coverage reports which are generated e.g. by jacoco to codecov for visualization and coverage tracking. A badge with the current code coverage and link to our codecov repository has been added to the main README.