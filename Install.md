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
This project is designed to run on Ubuntu 16.04. It will work on other platforms as well, but the automatic install script has only been tested on Ubuntu 16.04.

### Automatically install requirements
```bash

# run install script
cd docker
./install-requirements.sh

```

### Manually install requirements:
- Docker & Docker Compose
- NodeJS
- Certbot

To run this project on another platform, simply install Docker, NodeJS and the other requirements listed in the [install script](https://github.com/mapic/kart-og-medvirkning/blob/master/docker/install-requirements.sh) to your platform.





## Configure 
### Install on custom domain
All you need to do to get the `nginx` configuration to work, is to replace the domain names in the config file with your own.


Edit the [nginx.conf](https://github.com/mapic/kart-og-medvirkning/blob/master/config/nginx.conf) file and replace the domain names in these blocks:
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