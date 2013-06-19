### Debian 7
Commands following a `#` prompt indicate that they must be performed by root.  Commands following a `$` prompt may be performed by any user.

```plain
# apt-get update && apt-get upgrade
# apt-get install build-essential git libmysqlclient-dev python
# apt-get install mysql-server
```

Now that dependencies are installed, we install node
```plain
$ mkdir src
$ cd src
$ wget http://nodejs.org/dist/v0.10.12/node-v0.10.12.tar.gz
$ tar xf node-v0.10.12.tar.gz
$ cd node-v0.10.12
$ ./configure
$ make
# make install
$ cd ..
```

Install CyTube:
```plain
$ git clone https://github.com/calzoneman/sync cytube
$ cd cytube
$ npm install
```

The software is now installed, see the below examples (I plan to add configuration documentation later) for configuration of MySQL and CyTube.

### CentOS
Contributed by https://github.com/coconono
> here are my compiled notes on setting up CyTube on a fresh CentOS install. 

CyTube setup
- Provision CentOS 
- stop the httpd service from running at startup
- Install Git: `yum install git`
- Install Node.js version 10
```sh
yum install openssl-devel gcc-c++
cd /usr/local/src
git clone -b v0.10 https://github.com/joyent/node
cd /usr/src/node
./configure
make
make install
```
- Install MySQL+tools: `yum install mysql-server mysql php-mysql mysql-devel mysql-libs`
- Configure MySQL
`mysql -u root` (note you’ll want to set your mysql root pass to something other than the OS root pass)
```sql
create database syncdb;
grant usage on *.* to monty@localhost identified by ‘some_pass’;
grant all privileges on syncdb.* to monty@localhost ;
```
(you’ll want to setup your own username and password, DO NOT JUST BLINDLY COPY)

- Install Sync project
```sh
cd /usr/src/
git clone https://github.com/calzoneman/sync
cd /usr/src/sync
npm install
```

- configure sync
```sh
cd /usr/src/sync
emacs (or vim or nano) config.js (db name is syncdb, user monty, pass some_pass, port 80)
cd /usr/src/sync/www/assets/js
emacs (or vim or nano) iourl.js (same info you put into config.js)
```

- start Sync
```sh
cd /usr/src/sync
nohup node server.js &
```

### Ubuntu

- Install dependencies:
```sh
sudo apt-get install build-essential git libmysqlclient-dev mysql-server
```
- Install node
```sh
git clone -b v0.10 https://github.com/joyent/node
cd node
./configure
make
sudo make install
```
- Install CyTube
```sh
git clone https://github.com/calzoneman/sync
cd sync
npm install
```
- Set up MySQL
`mysql -u root -p`
```sql
create database cytube;
grant usage on *.* to user@localhost identified by 'some_pass';
grant all privileges on cytube.* to user@localhost ;
```
(Choose a user/password to suit your needs)
- configure sync
```sh
cd /usr/src/sync
nano config.js (db name is cytube, user you chose, password you chose, choose a port)
cd /usr/src/sync/www/assets/js
nano iourl.js (same info you put into config.js)
```
- start Sync
```sh
nohup node server.js &
```