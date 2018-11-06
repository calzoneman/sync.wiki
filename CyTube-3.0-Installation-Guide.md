This guide will walk you through installing and configuring CyTube on a Linux server.  If you have questions, feel free to stop by IRC ([irc.esper.net#cytube](http://webchat.esper.net/?channels=cytube)).  calzoneman is the developer behind CyTube, but other users in the channel may be able to help as well.

# Table of Contents
  1. [Requirements](#wiki-requirements)
  2. [Installation of prerequisites](#wiki-installation-of-prerequisites)
  3. [Installation of CyTube 3.0](#wiki-installation-of-cytube-30)
  4. [Configuration](#wiki-configuration)
  5. [Running](#wiki-running)
  6. [Maintenance](#wiki-maintenance)
  7. [Importing a CyTube 2.4.6 database](#wiki-importing-a-cytube-246-database)

# Disclaimer

The current installation and configuration procedures are not beginner-friendly.  This is something I hope to address in the future (simplifying installation and configuration), but as of today, it is what it is.  If you don't have knowledge/experience in the following areas, you are likely to have a difficult time installing and operating this server software:

  * Linux system administration
  * Webserver administration
  * Web development
  * Database administration
  * Basic debugging skills

# Requirements

Requirements listed are for the server.  The website itself is compatible with most modern browsers (older devices, such as mobile phones and game consoles, may have compatibility issues).

## Operating System

| **OS** | **Supported** | **Notes** |
| -- | -- | -- |
| Linux (64-bit/amd64) | **Yes** | Older distributions (e.g. Ubuntu 12.04) may have compatibility issues with newer versions of the code. |
| Linux (32-bit/x86) | **?** | I don't own an x86 machine anymore and don't test on this architecture.  Some dependencies with C++ bindings may not work. |
| OS X/macOS | **Unofficially** ||
| FreeBSD | **Unofficially** | It has been a while since I tested this |
| Solaris | **Unofficially** | I only know of one person who submitted a patch for Solaris compatibility; I've never tried it myself |
| Windows | **No** | People have submitted reports of incompatibility in the past.  I don't currently have plans to investigate this. |

If you would like to report a compatibility issue or a known-working operating system that is not listed here, feel free to edit this wiki page and/or open an issue.

## System Requirements

CyTube is relatively lightweight in terms of CPU, memory, and bandwidth usage.  However, due to the software used, it will not run on shared webhosting; it requires a VPS or dedicated server.  I recommend at least 256MB RAM for a small server.  People have gotten by with less, but having sufficient RAM for MySQL to hold the database in memory will improve performance.

**Note 2017/12/01:** It has been a while since I actually tested on a machine this small; it's possible the newer versions of the software and its dependencies require more memory.  All official CyTube servers have at least 1GB RAM, although they are handling a lot more traffic than a smaller deployment would.  **TODO:** this should be validated in a VM and the wiki updated.

**NOTE:** while CyTube itself does not use much memory, `npm` will happily eat up gigabytes installing the dependencies.  You may need to use alternative installers, or temporarily increase the memory for installation if using a virtual machine.

Also note that with the latest 3.0 revision, MySQL must be at least 5.5.3 to accommodate the use of the utf8mb4 character encoding. Some linux distros only have MySQL 5.1 available in the stock repos(CentOS 6 for example).

CyTube has a standalone webserver, so it is not necessary to use Apache or another webserver to serve content.  You may use a 3rd party webserver in reverse proxy mode if you wish. [cytu.be](http://cytu.be) runs nginx, which proxies back good requests to CyTube (and takes care of blocking bad requests and rate limiting before requests even reach CyTube).  Configuring a reverse proxy is outside the scope of this guide.

For installation purposes I will assume you have full root access to the server, whether it be a virtual server or physical hardware.  I do not support installing CyTube on shared hosting platforms such as OpenShift or Heroku.

# Installation of prerequisites
## Dependencies
### Debian / Ubuntu
```sh
apt-get update && apt-get upgrade
apt-get install build-essential git python mysql-server
```

### CentOS
```sh
yum update
yum install git openssl-devel gcc-c++ mysql-server mysql mysql-devel mysql-libs
```

Please make sure that during the installation of MySQL, you choose a secure password for the root user.

## node.js

For best results, use the current LTS or Stable release of node.js (please reference [the node.js release schedule](https://github.com/nodejs/Release) and [official website](https://nodejs.org/en/).  v0.12.x and v0.10.x are no longer supported and will not run CyTube.  Many Debian and Red Hat based distributions **do not** include a suitably up to date version of node.js, so I recommend following the instructions on https://nodejs.org/en/download/package-manager/ to install it from the third-party nodesource repo.  Otherwise, you can compile it yourself or download a precompiled release from the node.js website.

# Installation of CyTube 3.0

## User account

You should set up a user account that the CyTube process will run as.  Don't use root.  Just don't.  You can use your user account, or add a new one (there are plenty of guides on how to add a new user on your favorite distribution).

## Cloning from git

`cd` to the directory where you want your CyTube server.  Execute the following command to download the code from the Git repository:

```sh
git clone -b 3.0 https://github.com/calzoneman/sync
```

You can optionally specify a folder name after the repository URL to rename the folder something else instead of `sync`.

## NPM dependencies

**DO NOT RUN NPM AS ROOT.**  `npm` does not run pre/postinstall scripts when executed as root, for safety reasons, but [logs a warning instead of failing](https://github.com/npm/npm/issues/18060).  This causes the installation to be incomplete, and the software won't work correctly.

Even if you plan to use the setuid feature to run as root and drop privileges, the software should be installed as a non-root user.

```sh
cd sync
if [ "$(whoami)" = "root" ]; then
  echo "Do not run this as root!"
else
  npm install
fi
```

### npm performance

CyTube has a lot of dependencies, and some of them bring in very large dependency trees (for example, `babel`).  For this reason, `npm install` may attempt to consume several gigabytes of RAM and fail when running out of memory, which leads to errors due to an incomplete installation.  On systems with a small amount of RAM, you can try using an alternative installer like [`pnpm`](https://github.com/rstacruz/pnpm):

```
sudo npm install -g pnpm node-gyp
rm -rf node_modules
pnpm install
```

If this does not work, you can try using my janky little script that installs modules one at a time: https://gist.github.com/calzoneman/73929b0215cc5332367b9283fdf18aec

# Configuration

## Database

You will need to log in to your MySQL server as root to create a user and database for CyTube:

```sh
mysql -u root -p
# ENTER PASSWORD
```

```sql
GRANT USAGE ON *.* TO cytube3@localhost IDENTIFIED BY 'super_secure_password';
GRANT ALL PRIVILEGES ON cytube3.* TO cytube3@localhost;
CREATE DATABASE cytube3;
QUIT;
```

### Note for MySQL users

If you are using MySQL (not the MariaDB fork), you may run into issues with CyTube's use of `DEFAULT 0` for certain timestamp columns, resulting in this error: `Error: ER_INVALID_DEFAULT: Invalid default value for 'last_loaded'`.  This is because MySQL defaults to setting SQL mode `NO_ZERO_DATE`, which is deprecated.  You can fix it by running the following command as the MySQL root user:

```sql
SET GLOBAL sql_mode = replace(@@global.sql_mode, 'NO_ZERO_DATE,', '');
```

## Configuration File

**NOTE: The configuration file is somewhat confusing and messy.  This is a known issue that I'm planning to work on.**

First, copy the template:

```sh
cp config.template.yaml config.yaml
```

Next, edit `config.yaml` with your favorite text editor.  The template is well-commented with what most of the config keys are for, so I will omit explaining all of them in detail, but I would like to make a few general notes:

  * The server dynamically generates links as `http://http.domain:http.port/path`.  If you want to override this, you can set `http.full-address` to the desired root.  For example, http://cytu.be runs on port 8080, but I want requests to go through nginx on port 80 rather than `http://cytu.be:8080`, so I have `full-address: 'http://cytu.be'` in the `http` block of my configuration.
  * `http.root-domain` has to do with the way cookies work.  If your server will be accessible from multiple subdomains (e.g. `a.mysite.com`, `b.mysite.com`), then you must set the root domain to the common domain between them (e.g. `mysite.com`).
  * As a convention, keys called `host` specify an IP address to bind to (if your server has multiple IP addresses), and keys called `domain` specify the domain name (e.g. `mysite.com`).
  * Binding a port number below 1000 requires running the server as root.  This is one of the reasons I use nginx as a reverse proxy.

# Running

Congratulations, your CyTube server is now configured!  You can launch it with `node index.js`.  On the first run, your server will initialize the database, log files, and channel data folders.  You should be able to connect to your server on the port specified.

Once you have registered your first account, you can use the following commands to assign yourself site admin rights:

```sh
mysql -u cytube3 -p
# ENTER PASSWORD
```

```sql
UPDATE `users` SET global_rank=255 WHERE name='calzoneman';
```

Any rank >= `255` has site administrator permissions.

## Persistence
There are a few options for keeping the server running after you close your SSH session:
  * `nohup node index.js &`
  * screen
  * tmux
  * [upstart](http://upstart.ubuntu.com/)
  * forever

nohup, screen, and tmux are all available as packages on major distributions. Forever comes with npm. upstart is available on Ubuntu 6.10 and later.  I have also provided a simple `run.sh` script that will automatically restart the server if it crashes.  On my server, I launch it as `screen ./run.sh`.


### Forever setup

Install forever with this command:

```bash
sudo npm install -g forever
```

And then start cytube with:

```bash
forever index.js
```

Or as a service:

```bash
forever start index.js
```

Forever restarts your app when it crashes or stops for some reason. To restrict restarts to 5 you could use:

```bash
forever -m5 index.js
```

To list all running processes:

```bash
forever list
```

Note the integer in the brackets and use it as following to stop a process:

```bash
forever stop 0
```

Restarting a running process goes:

```bash
forever restart 0
```


### Upstart Example

First, create the configuration file.  The example below assumes you've cloned the repo to `/home/ubuntu/sync`.  Change this directory as necessary.

```bash
cat > /etc/init/cytube.conf << EOF
description "CyTube"

start on (filesystem and net-device-up)
stop on runlevel [!2345]

setuid ubuntu

respawn
respawn limit 2 60

chdir /home/ubuntu/sync

script
  exec /home/ubuntu/sync/run.sh
end script

emits CyTube-running 
EOF
```

Next, start the service using upstart:

```bash
sudo service cytube start
```

# Maintenance

## Git updates

CyTube is actively developed and updates frequently to fix bugs and add new features.  Git provides a convenient way for you to keep up with these updates.  `cd` to the directory containing CyTube, and execute `git pull` to retrieve the latest code.  As of September 2015, you must also run `npm install`, `npm run postinstall`, or `npm run build-server` to build the changes from `src/` to `lib/`.  After this, restart the server for the changes to take effect.

## Backups

You should take frequent backups in case something happens to your server.  The database and channel data can be backed up like so:

```sh
mysqldump --quick --skip-lock-tables -u cytube -psupersecretpassword cytube > my_database_backup.sql
tar cjf my_channels_backup.tar.bz2 chandump
```
# Appendix A: Example config using nginx with SSL

This example configuration shows how to set up nginx as a reverse proxy for CyTube's webserver and enable SSL.  Note that the reverse proxy only proxies HTTP requests; websockets connect directly through the https port configured in CyTube's config.yaml.

```
# /etc/nginx/sites-available/cytube
server {
        listen 443 ssl;
        server_name sub.example.com;

        ssl_prefer_server_ciphers on;
        ssl_certificate /etc/letsencrypt/live/sub.example.com/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/sub.example.com/privkey.pem;

        location ~ .* {
                proxy_pass http://127.0.0.1:8080;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
                proxy_set_header Host $http_host;
        }
}
```

```
# config.yaml
listen:
  - ip: ''
    port: 8080
    http: true
  - ip: ''
    port: 8443
    https: true
    io: true

http:
  root-domain: 'sub.example.com'

https:
  enabled: true
  default-port: 8443
  domain: 'https://sub.example.com'
  keyfile: 'privkey.pem'
  passphrase: ''
  certfile: 'fullchain.pem'
  cafile: ''
  ciphers: 'HIGH:!DSS:!aNULL@STRENGTH'
```