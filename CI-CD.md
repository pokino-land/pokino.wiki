# Continuous Integration (CI)
We use [Travis CI](https://travis-ci.com/github/matthaeusheer/pokino) as a continuous integration service for the project. Our travis pipline (see [.travis.yml](https://github.com/matthaeusheer/pokino/blob/main/.travis.yml) file) consists of 3 steps: _test_, _build_, _deploy_. 

![ci](https://github.com/pokino-project/pokino/blob/main/wiki/ci_pipeline.PNG "CI pipeline")

Every service in our micro-service setup is a nested travis pipeline with its own travis file and is being imported at the top level travis file. Since the build step represents a complete build of the full application (e.g. for end-to-end testing), it is also contained in the top-level travis file. We test our services isolated in docker containers which are built and run on the travis virtual machine. That way our tests are reproducible and run in the very same environment in which the application will be finally deployed.

For every pull request travis runs the continuous integration pipeline without the deployment step.

![ci](https://github.com/pokino-project/pokino/blob/main/wiki/travis_pr_build.PNG "CI pipeline")





# Continuous Deployment (CD)
Whenever a pull request is succesfully merged into the main branch, our CD pipeline builds the docker images from the new main branch code base and pushes those to our docker registry on [docker hub](https://hub.docker.com/repository/docker/matthaeusheer/pokino-game). Every service has its own repository on the docker registry. Images created upon a merge into master are taged with ":latest" while release images are tagged with the respective version of the release, e.g. ":0.1.5". After being pushed onto the registry upon a successful merge of a pull request into the main branch, the deployment pipeline logs on into google cloud by using a so-called service account. It will then perform an ssh command on the virtual machine where the application is being deployed to pull the latest docker images from the registry and re-start the application on the fly with the updated images.

To connect travis with the google cloud service account we use a key-file (**pokino-312318-d0c162062d59.json.enc**). This key-file is encrypted using openSSL and the keys for decryption are stored as environment variables in travis. The key-file is then used with the google cloud cli to authenticate as service account and to execute the script.

Deployment steps:

- build everything with docker-compose build

- push built images to docker hub

- decrypt key-file.json with openssl

- install google cloud cli

- authenticate as service account with key-file

- execute deployment script on google compute engine

- deployment script stops all running container, pulls latest images from docker hub, and reruns these new images

Compute Engine Ip: **http://34.65.96.186:4200/**


# Useful resources
- Google Cloud Service Account SSH commands: https://cloud.google.com/compute/docs/tutorials/service-account-ssh?hl=de