# Plan

### Locales

1. Set up locales
  * `sudo dpkg-reconfigure locales`

### Git

1. Install
  * `sudo apt-get install git`
2. Configure (**not for root**)
  * `git config --global user.name "YOUR NAME"`
  * `git config --global user.email "YOUR EMAIL ADDRESS"`

### MongoDB v2.4

**Be sure to have more than 4GB for /var folder (or 500MB using smallfiles)**

1. Import PGP key
  * `sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10`
2. Create a /etc/apt/sources.list.d/mongodb.list file
  * `echo 'deb http://downloads-distro.mongodb.org/repo/debian-sysvinit dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list`
3. Reload package database
  * `sudo apt-get update`
4. Install packages
  * `sudo apt-get install mongodb-10gen`
5. Start MongoDB service
  * `sudo /etc/init.d/mongodb start`
6. Check logs in `/var/log/mongodb/mongodb.log`
7. **For small files:**
  * Add `smallfiles = true` to `/etc/mongodb.conf`
  * Run with updated config `mongod -f /etc/mongodb.conf`

### Node.js

1. Install curl if missing
  * `sudo apt-get install curl`
2. Download node.js
  * `sudo curl -sL https://deb.nodesource.com/setup | sudo bash -`
3. Install Node.js
  * `sudo apt-get install -y nodejs`

### Configure dependencies

1. n `sudo npm install -g n`
2. gulp `sudo npm install -g gulp`
3. forever `sudo npm install -g forever`

### Set up app

1. Create web user `useradd -mrU web`
2. `mkdir /var/www`
3. `chown web /var/www`
4. `chgrp web /var/www`
5. `cd /var/www`
6. `sudo web`
7. **For test purpose:** `git clone https://github.com/dickeyxxx/node-hello-world`
8. `git clone https://github.com/zaynetro/lukkari.git`

**To host node.js app on port 80 without nginx:**(redirect from 80 to 8080)
* `sudo iptables -A PREROUTING -t nat -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080`

**Undo:**
* `sudo iptables -D PREROUTING -t nat -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080 `