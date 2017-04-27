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

If this doesn't work, see the [Manual Install](https://github.com/mapic/kart-og-medvirkning/wiki/Manual-Install)