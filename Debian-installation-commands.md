# Plan

### Locales

1. Set up locales
  * `dpkg-reconfigure locales`

### Git

1. Install
  * `apt-get install git`
2. Configure (**not for root**)
  * `git config --global user.name "YOUR NAME"`
  * `git config --global user.email "YOUR EMAIL ADDRESS"`

### MongoDB v2.4

**Be sure to have more than 4GB for /var folder (or 500MB using smallfiles)**

1. Import PGP key
  * `apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10`
2. Create a /etc/apt/sources.list.d/mongodb.list file
  * `echo 'deb http://downloads-distro.mongodb.org/repo/debian-sysvinit dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list`
3. Reload package database
  * `apt-get update`
4. Install packages
  * `apt-get install mongodb-10gen`
5. Start MongoDB service
  * `/etc/init.d/mongodb start`
6. Check logs in `/var/log/mongodb/mongodb.log`
7. **For small files:**
  * Add `smallfiles = true` to `/etc/mongodb.conf`
  * Run with updated config `mongod -f /etc/mongodb.conf`

### Node.js

1. Install curl if missing
  * `apt-get install curl`
2. Download node.js
  * `curl -sL https://deb.nodesource.com/setup | sudo bash -`
3. Install Node.js
  * `apt-get install nodejs`

### Nginx

1. Install
  * `apt-get install nginx`
2. Configure
  * `cd /etc/nginx/sites-available/`
  * `nano lukkari.local`
  * Paste configuration *(can be found in the end of this document)*
  * `cd ../sites-enabled`
  * `ln -s /etc/nginx/sites-available/lukkari.local lukkari.local`
  * `rm default`
3. Reload
  * `/etc/init.d/nginx reload`

### Apache2

1. Disable apache2
  * `update-rc.d apache2 disable`

### Configure dependencies

1. n `npm install -g n`
2. gulp `npm install -g gulp`
3. forever `npm install -g forever`

### Set up app

1. `cd ~/`
2. `mkdir www && cd www`
3. `git clone https://github.com/zaynetro/lukkari.git`
4. `cd lukkari`
5. `npm install`
6. `gulp jade`
7. `gulp templates`
8. `gulp scripts`
9. `gulp min-css`
10. `gulp min-js`
11. Specify mongodb uri in `bin/forever`
12. `nohup bin/forever > logs/server.log &` [Source](https://stackoverflow.com/questions/4797050/how-to-run-process-as-background-and-never-die)


## Other

**To host node.js app on port 80 without nginx:**(redirect from 80 to 8080)
* `sudo iptables -A PREROUTING -t nat -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080`

**Undo:**
* `sudo iptables -D PREROUTING -t nat -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080 `

### Nginx configuration

```
upstream lukkari_web {
        server 127.0.0.1:8000;
}


server {
        client_max_body_size 5M;
        listen 0.0.0.0:80;
        server_name lukkari.local lukkari;
        access_log /var/log/nginx/lukkari.log;

        location / {
          proxy_set_header Upgrade $http_upgrade;
          proxy_set_header Connection "upgrade";
          proxy_read_timeout 86400;

          proxy_set_header X-Real-IP $remote_addr;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header Host $http_host;
          proxy_set_header X-NginX-Proxy true;
          proxy_http_version 1.1;
          proxy_pass http://lukkari_web;
          proxy_redirect off;
        }
}
```