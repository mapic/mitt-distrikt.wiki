# Install


## Get code
Install [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) and clone the project:
```bash

# download the code from Github
git clone git@github.com:mapic/kart-og-medvirkning.git

```
## Install requirements
This project is designed to run on Ubuntu 16.04. It will work on other platforms as well, but the install script is made for Ubuntu 16.04. 

To run this project on another platform, simply install Docker, NodeJS and the other requirements to your platform listed in the [install script](https://github.com/mapic/kart-og-medvirkning/blob/master/docker/install-requirements.sh).

### Requirements
- Docker & Docker Compose
- NodeJS
- Certbot

### Automatically install requirements
```bash

# run install script
cd docker
./install-dependencies.sh

```