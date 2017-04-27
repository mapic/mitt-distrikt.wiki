# Short version
```bash
# download and install
git clone git@github.com:mapic/kart-og-medvirkning.git
cd kart-og-medvirkning
cd docker
./install-requirements.sh # tested with Ubuntu 16.04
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
cd kart-og-medvirkning

```
## Install requirements
This project is designed to run on Ubuntu 16.04. It will work on other operating system (like Windows or OSX) as well, but the automatic install script has only been tested on Ubuntu 16.04.

### Automatically install requirements
```bash

# On Ubuntu 16.04
cd docker
./install-requirements.sh

```

### Manually install requirements:
- [Docker](https://docs.docker.com/engine/installation/)
- [Docker Compose](https://docs.docker.com/compose/install/)
- [NodeJS](https://nodejs.org/en/download/)
- [Certbot](https://certbot.eff.org/)

To run this project on another platform, simply install the requirements listed above to your operating system.





## Configure 
### Configure your domain
You need two domains for this project, both of which can point to the same IP: One root level domain for the webserver ([example.com](example.com)) and one subdomain for the Wordpress blog ([blog.example.com](blog.example.com)). 

1. Set the DNS `A record` of both domains to your server's IP.
2. Edit the [nginx.conf](https://github.com/mapic/kart-og-medvirkning/blob/master/config/nginx.conf) file and replace the domain names in these blocks:
```yml
############################################
# replace with your domain name
############################################
server_name                     example.com;
############################################
```
3. That's all!

## Start server
In root folder of the project, run:
```bash
./restart-containers.sh
```