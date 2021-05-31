This document is the main documentation for the final delivery of our project for the Advanced Software Engineering course.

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
- The opponent will see exactly how the other player throws its ball using live streaming over websockets.
- The wind from the current weather situation will affect the flying curve of the Pokéball additional to gravity.
- The game ends when a player has caught five Pokémon.
- Both players will switch back to the lobby - ready for the next duel.


## Services and Components
The application is set up as a micro-service architecture and sub-divided into front- and backend services. The _pokino-app_ frontend is not subdivided into several services and is implemented using the [Angular](https://angular.io/) framework. The three backend services are implemented as [Java Spring Boot](https://spring.io/) applications.

<p align="center">
  <img width="700" src="https://github.com/pokino-land/pokino/blob/main/wiki/pokino-services.png">
</p>

### Game Service
Main responsibilities: Track player login and their status (waiting in lobby, ready to play queue), manage games incl. the game state machine, provide communication protocols for game setup and game play / streaming and provide leaderboard data.
The following state-machine diagram depicts the state machine logic, which is being implemented in the backend. Every state needs to handle incoming game events and returns an instance of the subsequent state while tracking the event that led to the new state. Since a game state machine is attached to every game instance which are all together managed by a global game manager class which has no access to the actual states, the game manager class itself is registered as an observer to game states to take down whole game instances as soon as they switch into the shutdown state. The game services exposes several REST endpoints for the frontend to initialise and interact with running games as described in our global swagger specification.
<p align="center">
  <img width="600" src="https://github.com/pokino-land/pokino/blob/main/wiki/game_state_machine.png">
</p>

The following flow diagram shows the game initialization procedure whichis a combination of REST and websocket (WS) calls to start the game for both frontend clients in a proper way.
<p align="center">
  <img width="950" src="https://github.com/pokino-land/pokino/blob/main/wiki/game_initialisation_protocol.png">
</p>

Game play mode relies heavier on websocket communication to constantly stream the game state observed and calculated by the playing player to the currently non-playing player. For coarse game state updates such as caught Pokémon events, the frontend client will inform the backend via an appropriate REST endpoint. This is depicted in the following flow diagram. Turn-taking switches are send from the backend to the frontend via a switch websocket topic.
<p align="center">
  <img width="950" src="https://github.com/pokino-land/pokino/blob/main/wiki/game_play_protocol.png">
</p>

### Pokemon Service
Expose easy to consume Pokémon data for the frontend in the form of GET endpoints to retrieve specific or random Pokémon objects. This service holds an in-memory H2 database which has been filled with the Pokémon data from the public kaggle dataset.

### Weather Service
To include additional behaviour such as changing backgrounds and wind within the game, this service provides corresponding endpoints to be consumed by the frontend.
Initially, we pulled the weather from an API called [OpenWeatherMap](https://openweathermap.org/). We used to call its API with a designated key and harvest some weather details to include in our game. Since actual weather only changes very slowly and this would not be visible in our application, we changed the weather stats to be randomly generated. This means that we initially fetched resources from an additional API, but rejected these changes again for a nicer experience. Since calling another external API was one of the requirements, we left the code that would call the API still in the WeatherController.java class as a proof that we did fulfill this requirement.

### Frontend
The frontend primarily serves two roles:
- as an interface for the user which he can use to register with a name and set up to play;
- and as the host of the actual game screen, in which all the rendering is done.
To achieve this, the frontend uses an ApiService that handles the calls to all of the backend services and their responses. This service acts as the base of other services and is injected into selected components that directly need to call an API endpoint.
In addition, There is a GameStreamingService that handles the real-time game streaming with the Game service in the backend via STOMP.
The Frontend is organised into the following 

## Technologies
### Core Technologies
<p align="center">
  <img width="600" src="https://github.com/pokino-land/pokino/blob/main/wiki/core_technologies.png">
</p>

### Auxiliary Technologies
<p align="center">
  <img width="600" src="https://github.com/pokino-land/pokino/blob/main/wiki/auxiliary_technologies.png">
</p>

### Technologies Decision Making
#### Frontend Framework
This choice is based on the fact that Angular is a popular full-fledged frontend framework backed by a large community and support. Furthermore, one team-member had substantial experience in using Angular while a second one was keen to learn more about it. 

#### Rendering
ThreeJs offered couple of examples which worked quite out-of-the-box and a convincing set of features which we needed to setup our rendering pipeline. Initial tests showed that it integrates well with our Angular frontend setup.

##### Java Backend and Spring Boot Framework
We would mainly weight Java against Python as the main language to use in the backend services. We had experience in either but opted for the safety net of a statically typed language which is a clear advantage of Java over Python. Also, Matthäus uses Java Spring at work and was eager to dive deeper into the technology. The Spring ecosystem is a popular choice for web backend systems and we were eager to learn more about it. It has excellent support for database integration via [Spring Data JPA](https://spring.io/projects/spring-data-jpa) as well as easy to setup REST endpoint capabilities using [Spring MVC](https://docs.spring.io/spring-framework/docs/current/reference/html/web.html). Furthermore it has good support for [websockets](https://de.wikipedia.org/wiki/WebSocket#:~:text=Das%20WebSocket%2DProtokoll%20ist%20ein,der%20auch%20WebSockets%20unterst%C3%BCtzt%2C%20herzustellen.) using the [STOMP](https://stomp.github.io/) protocol. Using Spring Boot allowed us to fire up running web services very quickly and manage the dependencies via Maven very easily. One drawback of using Maven with Docker is that the Maven cache is not persistent within the image which leads to long built times. This can be mitigated by mounting a local maven cache into the container but this comes at the cost of giving up some notions of inherent encapsulation of containers.

##### Auxiliary Technologies
The provided stack pretty much covers state-of-the-art tooling such as Postman or Swagger and easy-to-use cloud services. The only controversial technology here is GCP for the deployment. Please refer to the deployability section down below for a more in-depth discussion.

# Source Code Structure
## Single- vs Multi-Repository Setup
We opted for a single-repository to facilitate development and the reviewing process. It is far more suitable for a project this size and has no drawbacks when it comes to implementing a micro-service architecture as long as the single services are well separated logically and structure-wise. 

## Code Directory Structure
To separate the front- and backend we put those into two separate top-level directories. The backend then holds sub-directories for each micro-service which are implemented as Spring Boot applications each. The micro-services and the backend only communicate via REST or websockets, so there is no coupling of code and each service can be deployed independently. Additional folders hold assets or documentation such as the api folder which holds the [OpenAPI](https://swagger.io/) specification for the communication between the micro-services.
```
├── api
├── assets
├── backend
│   ├── game
│   │   └── src
│   │       ├── main
│   │       └── test
│   ├── pokemon
│   │   └── src
│   │       ├── main
│   │       └── test
│   └── weather
│       └── src
│           ├── main
│           └── test
├── frontend
│   └── pokino-app
│       ├── e2e
│       ├── node_modules
│       └── src
└── wiki
```

Just for fun, some number crunching...   
:zero: :zero: :zero: :three: developers  
:zero: :zero: :seven: :nine: pull requests  
:zero: :two: :five: :one: commits  
:two: :six: :nine: :zero: lines of java code  

# Tasks Scheduling
## Agile Development
We started with a "light" scrum workflow in mind that include weekly meetings, a product backlog and a sprint backlog paired with an appropriate review process. Over the course of the project we transitioned into a more kanban-like workflow while keeping the weekly meetings. This process was far more suitable for this project compared to defined weekly sprint backlogs and resulted in smoother development and progress. Every week we would review the process, discuss challenges and potentially combine our results in pair programming sessions if needed. We made heavy use of the Github issues and Projects capabilities to track our issues and review open pull requests. 
<p align="center">
  <img width="800" src="https://github.com/pokino-land/pokino/blob/main/wiki/kanban.png">
</p>

## Task Segmentation
Matthäus was responsible for the backend services while Leo and Steven took care of the frontend and rendering components. That way, we had clear responsibilities throughout the project and would make individual progress without relying on other peoples work too much. We could easily synchronise in our weekly meetings to wire new features which have been implemented in the back- and frontend separately.

# Versioning
The following image shows our simple versioning model we would start with. Please refer to the Git Workflow section right above for the branching setup. We skipped the weekly releases from master since we quickly would implement a running CD pipeline. To focus on agile development and running code, we regarded every automatic deploy from the main branch after every merged pull request as a directly deployed mini-release.
<p align="center">
  <img width="600" src="https://github.com/pokino-land/pokino/blob/main/wiki/branching_model.png">
</p>

# Pull Requests & Merging
## Git Workflow, Pull Request and Review Process
Our main branch is protected s.t. one cannot push directly onto main without a review. We require one review per pull request from a team mate. For every feature we branch away from the main branch (in rare occasion, if it made sense from other feature branches) and merge back into main only through pull requests. Our reviews yielded fruitful discussions and made sure we follow consistent coding patterns and style guidelines.

## CI/CD Pipeline
<p align="center">
  <img width="600" src="https://github.com/pokino-land/pokino/blob/main/wiki/ci_cd_pipeline.png">
</p>
Whenever a pull request is succesfully merged into the main branch, our CD pipeline builds the docker images from the new main branch code base and pushes those to our docker registry on docker hub. Every service has its own repository on the docker registry. Images created upon a merge into master are taged with ":latest" while release images are tagged with the respective version of the release, e.g. ":0.1.5". After being pushed onto the registry upon a successful merge of a pull request into the main branch, the deployment pipeline logs on into google cloud by using a so-called service account. It will then perform an ssh command on the virtual machine where the application is being deployed to pull the latest docker images from the registry and re-start the application on the fly with the updated images.

To connect travis with the google cloud service account we use a key-file (pokino-312318-d0c162062d59.json.enc). This key-file is encrypted using openSSL and the keys for decryption are stored as environment variables in travis. The key-file is then used with the google cloud cli to authenticate as service account and to execute the script.
[more details](https://github.com/pokino-land/pokino/wiki/CI-CD)

## Running the Application
The whole application can be started on any system running Docker with one single command:
```
docker-compose up
```
This will pull the docker images from our public docker-hub repositories (in case they are not available locally yet) and start the application. When the source code is available, the images can be built easily using 
```
docker-compose build
```
The application can then be accessed in any browser on 
```
localhost:4200
```
Please note the ports for the backend services in the [ports](https://github.com/pokino-land/pokino/wiki/Ports) page of the wiki documentation.

## Deployment on Google Cloud Platform
Google Cloud Platform (GCP) offers several services to host and run container-based applications. We opted for the variant with most flexibility by renting a bare Ubuntu 18.04 instance on the Google Cloud Compute Engine. This means that we had to install docker on the virtual machine ourselves before being able to deploy our application. On the flip side we have full freedom over the machine and can set it up in any way we want and install any tools we desire. Every new user on GCP is being granted a 300$ budget for any service on GCP. We rented a relatively small VM with 2GB of memory and two skylake-based CPUs. By the end of the project we had 260$ left from our budget. Additional actions were required to whitelist the appropriate ports on the machine as well as granting access to all our team members and the service account for the continuous deployment pipeline. For more details on the continuous deployment pipeline, please see CI/CD Pipeline above.

# Testing & Quality Checks
## Frontend
### Unit Testing with Karma/Jasmine
The frontend uses [karma](https://karma-runner.github.io/latest/index.html) and [jasmine](https://jasmine.github.io/) for unit testing the components and services. This is the standard testing framework for angular aplications and well supported by an active community, which is why we chose to stick with this setup.

### E2E Tests with [Protractor](https://www.protractortest.org/)
Initially, we wanted to test the rendered game using protractor: this would have enabled us to fully harness the potential of end-to-end tests in that we could have tested the fully rendered game. Due to time reasons, we could unfortunately not implement these tests. It would have been a useful addition to the project for directly testing the final game mechanics, and would be on the top of our bucket list if we had more time.

## Backend
The backend uses the popular [junit5](https://junit.org/junit5/docs/current/user-guide/) testing framerwork. Functionality is being tested in (i) unit and (ii) integration tests. Unit tests usually cover single logical entities of code without any further dependencies while integration tests use mocking by means of the popular [mockito](https://site.mockito.org/) library. We use [jacoco](https://github.com/jacoco/jacoco) to generate code coverage reports for backend services. These are pushed to codecov during the CI process using travis.

## Code Coverage
As described in the CI/CD section, every service holds its own travis definition file. It is responsible to push the code coverage reports which are generated e.g. by jacoco to codecov for visualization and coverage tracking. A badge with the current code coverage and link to our codecov repository has been added to the main README.
The following image shows our code testing coverage over time. Given the short time-frame of the project and the wealth of features developed, we are more than happy with a coverage of 50%, although this can be pushed even further with ease.
<p align="center">
  <img width="800" src="https://github.com/pokino-land/pokino/blob/main/wiki/code_coverage.png">
</p>

## Testing with Postman
To test our running application (e.g. querying the game statuses) and run through scenarios easily (e.g. register players and start games), we did set up a shared postman collection with common functionalities. In this collection, we parametrized the host and ports to run queries against remote servers or local development servers.
<p align="center">
  <img width="800" src="https://github.com/pokino-land/pokino/blob/main/wiki/postman_collection.png">
</p>

# Conclusions
## General
In general we are confident that our project went very well and that we could meet all the requirements and in some cases even beyond. Especially when it comes to development style and the deployment of best-practice software engineering techniques. The game application is still a bit buggy, and in the hosted version on 34.65.96.186:4200/, turn-taking does not work (last time we tested locally, it did work however - seems to be a weird JSON parsing bug), but given the time that we had we think that the result is appealing. We also learned a lot in a variety of different fields, such as organizing a project, building backend applications with Spring Boot and frontend applications with Angular, rendering an actual game with ThreeJS, implementing real-time streaming via websockets, continuous deployment, continuous integration - and the list goes on. Building this application from scratch exposed us to all sorts of different problems and we feel that it greatly widened our horizons.

## Challenges
### Real-Time Streaming
We expected real-time streaming to be a complex task, but it really consumed a big part of our development time; getting everything to run smoothly with multiple open sockets, making sure everything was running synchronously and rendering were all very challenging tasks. We did learn a lot about the technicalities of real-time streaming during this process, however, and once everything worked out it meant all the more joy for our development team :)

#### RabbitMQ
Initially we wanted to stream using RabbitMQ; we spent a lot of time with researching this and setting everything up, only to realize that RabbitMQ was not really suitable for web applications like angular applications. This is why we switched to WebSockets with the STOMP protocol, which is specifically designed to accomodate for the web case.

### Travis Budget
Travis has a budget when using their virtual machines to run the CI/CD pipeline when using a free account. After a certain amount of builds the budget is used up, and no more automatic testing and builds are possible. Their premium account is quite expensive, so we just created a new travis account to start over with the free budget. We had to do this procedure several times, but the next time a different free to use service, would be better.

### Google Compute Engine Authorization
The connection of travis ci and the google compute engine is quite difficult. We didn't use the app engine which has some in-built travis support already, since we wanted to use our own deployment pipeline.