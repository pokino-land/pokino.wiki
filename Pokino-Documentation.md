# Idea & Motivation
In this project, we implemented  a  simple  multiplayer  Pokémon  catching  game  in  order  to  use the public [Pokémon kaggle dataset](https://www.kaggle.com/abcsds/pokemon) in a playful environment. Building a real-time, interactive multi-user web-application came along with a set of interesting technical challenges like building streaming services via web-sockets between several frontend clients and the backend which is being deployed as a micro-service architecture in the cloud.

# Application Design
![...](https://github.com/pokino-land/pokino/blob/main/wiki/pokino-services.png)

# Source Code Structure
We opted for a single-repository to facilitate development and the reviewing process. It is far more suitable for a project this size and has no drawbacks when it comes to implementing a micro-service architecture as long as the single services are well separated logically and structure-wise. 

## Frontend
The _pokino-app_ frontend is not subdivided into several services and is implemented using the [Angular](https://angular.io/) framework. This decision is based on the fact that Angular is a popular full-fledged frontend framework backed by a large community and support. Furthermore, one team-member had substantial experience in using Angular while a second one was keen to learn more about it. The frontend is implemented in 
```
├── api
├── assets
├── backend
│   ├── demo
│   │   └── src
│   ├── game
│   │   ├── src
│   │   └── target
│   ├── pokemon
│   │   ├── src
│   │   └── target
│   ├── weather
│   │   ├── src
│   │   └── target
│   └── websocket-demo
│       ├── src
│       └── target
├── frontend
│   └── pokino-app
│       ├── e2e
│       ├── node_modules
│       └── src
└── wiki
```

# Tasks Scheduling

# Versioning

# Pull Requests & Merging

# Documentation

# Deployability

# Tasting & Quality Checks