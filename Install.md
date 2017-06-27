# Short version
Tested on Ubuntu 16.04. You need to point two domains to your IP, and use them in the `install.sh` command below.
```bash
# download and install
git clone git@github.com:mapic/kart-og-medvirkning.git
cd kart-og-medvirkning/install

# install everything. include your domain names and email
./install.sh example.com blog.example.com your@email.com

# start server
./restart-containers.sh
```

If this doesn't work, see below.

# Long version
## Get the code
Install [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) and clone the project:
```bash

# download the code from Github
git clone git@github.com:mapic/kart-og-medvirkning.git
cd kart-og-medvirkning

```
## Install the requirements
This project is designed to run on Ubuntu 16.04. It will work on other operating system (like Windows or OSX) as well, but the automatic install script has only been tested on Ubuntu 16.04 (and probably won't work on anything but Ubuntu).

#### Automatically install requirements
```bash

# On Ubuntu 16.04
cd install
./install-requirements.sh

```

#### Manually install requirements:
To run this project on another operating system, simply manually install these dependencies:  
- [Docker](https://docs.docker.com/engine/installation/)
- [Docker Compose](https://docs.docker.com/compose/install/)
- [NodeJS](https://nodejs.org/en/download/)
- [Certbot](https://certbot.eff.org/)


## Create SSL certificates
You need two domains. Both should have an `A record` pointing to your webserver's IP. Run the command below to automatically create SSL certificates. (The port `443` needs to be available on your server.)
```bash
cd install
./create-ssl.sh example.com blog.example.com your@email.com
```

## Configure 
#### Configure your domain automatically
```bash
cd install
./edit-config.sh example.com blog.example.com
```

#### Configure your domain manually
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


## Start server
In root folder of the project, run:
```bash
./restart-containers.sh
```

## Security
To run security checks on Node packages, do: 
```bash 
# Node Security Project
sudo npm i nsp -g
nsp check

# Snyk Vulnerability database
sudo npm install -g snyk
snyk auth # to authenticate with account
snyk test
snyk wizard
```

##  Wordpress
```bash

# run wordpress
# see https://github.com/docker-library/docs/tree/master/wordpress
docker run --name some-wordpress -e WORDPRESS_DB_PASSWORD=example --link some-mariadb:mysql -p 8080:80 -d wordpress

# run linked mariadb 
docker run --name some-mariadb -e MYSQL_ROOT_PASSWORD=example -d mariadb:latest

# site is now available @ http://localhost:8080
# NB: only :80 doesn't seem to work...
```