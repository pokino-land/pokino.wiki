# Swagger API Specification
For internal API communication, we use a REST API which is specified through the `pokino_api-[version]-swagger.json` files in the api folder in the repo root folder.

## Versioning
We use [semantic versioning](https://docs.npmjs.com/about-semantic-versioning).

## Workflow to update internal API
Since collaboration on Swagger is premium and very expensive, we version our API via a checked in json file which we update and version via git. The workflow to do so is as follows:
- import the .json swagger specification file from the github repo into a swagger specification project
- apply the changes
- export specification (json unresolved)
- create new branch e.g. feat/swagger-api-update
- add updated specification with new version number, commit, push, pull request
