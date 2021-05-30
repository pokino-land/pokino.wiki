# Development Guidelines

## Git Workflow
### Simple branching model
- main: protected branch into which code from feature branches is being merged into via pull requests
- feature/<name>: one branch per feature, when completed pull request into main

This document will set the guidelines, best-practices, etc. we will follow throughout the project.

## Code Styling

### Frontend
#### Angular

We follow the [Angular Style Guide](https://angular.io/guide/styleguide) for naming conventions; concerning the architecural setup, we will use a Model-
View-based approach. Thus:

- naming follows the lowercase separated by underscores convention
- The front-end will be split into three folders:
– View: Here, all the components will be stored
– Model: All the game logic shall be placed in here, as well as any logical implementations that do not
directly affect the display of the app. This directory also contains all the angular module files.
– API: this folder holds all the services that connect to the back-end or to the database
each of these three folders may contain subfolders
- Each component’s file name shall be ’compName’.component.ts and ”.”.html respectively
- Each service’s file name shall be ’servName’.service.ts
- Each file that is not a component nor a service (e.g. game logic classes) shall be named ’className’.ts
- Limit files to maximally 400 lines of code - if you need more, chances are that these should be split onto multiple
services/components/etc.
- Use TSLint for style checking

#### ThreeJS Rendering
To distinguish the rendering part from the rest of the frontend, we use different code styling for this section. This means that:
- rendering class names should start with lower case and be in camel case, e.g. ’className’
- objects should generally take camel case and start with lower case as well, e.g. ’gameState’. Any objects that are directly involved in the rendering process should take the prefix 'm_' to signal that they are member variables

### Backend
We follow the [Spring Boot Style Guide](https://github.com/helpermethod/spring-boot-style-guide) for the backend; thus:
- Controller names in camel case
- Use dependency injection
- Use the textitfinal modifier on class variables and only one constructor to serialize Java classes; do not use
plain JavaBeans to serialize classes
- Do not involve Spring in unit tests - use AssertJ for testing

### API
We follow the [OpenAPI Style Guide](https://github.com/watson-developer-cloud/api-guidelines/blob/master/swagger-coding-style.md) for naming conventions and for the structuring of the API interfaces; thus:
- Model names in camel case
- Simple model names
- textitAdd meaningful descriptions to each property
- Simple model names
- Only use property types in the specification that are listed in the [types specification](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.2.md#dataTypes)
- see the reference for details on how to define [parameters](https://github.com/watson-developer-cloud/api-guidelines/blob/master/swagger-coding-style.md#parameters)