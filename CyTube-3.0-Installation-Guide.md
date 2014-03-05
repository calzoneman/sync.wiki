# Table of Contents
  1. Requirements
  2. Installation of prerequisites
  3. Installation of CyTube 3.0
  4. Configuration
  5. Importing a CyTube 2.4.6 database

# Requirements

CyTube is relatively lightweight in terms of CPU, memory, and bandwidth usage.  However, due to the software used, it will not run on shared webhosting; it requires a VPS or dedicated server.  I recommend at least 256MB RAM for a small server (this is for both CyTube and MySQL RAM usage).  People have gotten by with less, but having sufficient RAM for MySQL to hold the database in memory will improve performance.

For the purposes of this guide, I will assume you are installing on Linux.  I have tested CyTube on Arch, Debian, Ubuntu, and CentOS, on actual hardware, OpenVZ virtualization, and KVM virtualization.  It should work on BSD but I don't have access to a BSD machine to write out installation instructions.  You will need root access to install the required software.

# Installation of prerequisites

## Dependencies

### Debian / Ubuntu
```
# apt-get update && apt-get upgrade
# apt-get install build-essential git python mysql-server
```

### CentOS
```
# yum update
# yum install git openssl-devel gcc-c++ mysql-server mysql mysql-devel mysql-livs
```

Please make sure that during the installation of MySQL, you choose a secure password for the root user.

## node.js

Retrieve the latest source tarball from http://nodejs.org/.  At the time of writing, this is `node-v0.10.26.tar.gz`.  **WARNING:** Do **not** install the node package in Debian's repository.  It is horrendously out of date and will not work.  The Arch package `nodejs` in [community] is kept up to date.

```
$ tar xf node-v0.10.26.tar.gz
$ cd node-v0.10.26
$ ./configure
$ make
$ sudo make install
```

If your processor has multiple cores, you can speed up compilation by passing the `-j(#cores)` flag to the `make` step, for example on a quad core `make -j4`.

# Installation of CyTube 3.0

## User account

You should set up a user account that the CyTube process will run as.  Don't use root.  Just don't.  You can use your user account, or add a new one (there are plenty of guides on how to add a new user on <insert distribution name here>).

## Cloning from git

`cd` to the directory where you want your CyTube server.  Execute the following command to download the code from the Git repository:

```
$ git clone -b 3.0 https://github.com/calzoneman/sync
```

You can optionally specify a folder name after the repository URL to rename the folder something else instead of `sync`.

## NPM dependencies

```
cd sync
npm install
```

# Configuration