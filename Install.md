# Short version
```bash
# download and install
git clone git@github.com:mapic/kart-og-medvirkning.git
cd kart-og-medvirkning
cd docker
./install-requirements.sh
cd ..

# edit nginx.conf and add your domain where indicated
nano config/nginx.conf 

# start server
./restart-containers.sh
```

# Long version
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
./install-requirements.sh

```

## Configure 
### Install on custom domain
All you need to do to get the `nginx` configuration to work, is to replace the domain names in the config file with your own.


Look in the [nginx.conf](https://github.com/mapic/kart-og-medvirkning/blob/master/config/nginx.conf) file and replace the domain names in these blocks:
```yml
############################################
# replace with your domain name
############################################
server_name                 blog.meon.io;
############################################

```

There are two different domains, which should point to the same IP. You need to add an `A` record for this in your DNS.

## Start server
In root folder of the project, run:
```bash
./restart-containers.sh
```