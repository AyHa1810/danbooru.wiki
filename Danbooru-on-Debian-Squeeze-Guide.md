## **Note: this guide is severely outdated. Use [this guide](https://github.com/danbooru/danbooru/wiki/Ubuntu-Installation-Help-Guide) instead, which is easily adaptable to other distributions including Debian.**







***


This is an alternate guide to the [INSTALL.debian] [INSTALL.debian] script. Use the latest official release whenever possible. In case that didn't work well for you, then this walkthrough might help. Most of the steps here are taken from there. *This is still largely under construction; to be modified or scrapped later*

Differences between this guide and [INSTALL.debian] [INSTALL.debian]:
* All instances of user input using the word `danbooru` was replaced by `danbooru2` for clarity.
* Operations that don't require root access are run under a normal user account.
* Alternatives are also discussed if applicable.

Basic Requirements:
* internet connection
* Debian 6.0 "Squeeze" OS
* root access



# Summary

1. [Update Debian] [Update Debian]
2. [Create user account] [Create user account]
3. [Install PostgreSql] [Install PostgreSql]
4. [Install a Ruby manager] [Install a Ruby manager]
5. [Generate secret token and key] [Generate secret token and key]
6. [Install nginx] [Install nginx]
7. [Setup logrotate] [Setup logrotate]
8. [Clone Danbooru from GitHub] [Clone Danbooru from GitHub]
9. [TODO] [TODO]



# Steps

## 1. Update Debian

1.1. Switch to root. On a fresh base system Squeeze, `sudo` is not installed by default. Please refer to step 1.1.1 below. If you already have `sudo`, issue `sudo su` once to avoid typing `sudo` when performing successive root operations.
```shell
$ su
```

* 1.1.1. Install `sudo`.
```shell
# aptitude install sudo
```

* 1.1.2. Issue `visudo`.
```shell
# visudo 
```

* 1.1.3. Add your account to sudoers and save. In this example, we'll be using `kyou` as a user account.
```text
kyou    ALL=(ALL) ALL
```
_screencap_

1.2. Stop and remove `exim4` at startup.
```shell
# /etc/init.d/exim4 stop
# update-rc.d -f exim4 remove
```

1.3. Update packages. Some users will type `apt-get` but Debian recommends `aptitude`.
```shell
# aptitude update
```

1.4. Add necessary packages. Note: `sendmail-bin` conflicts with `exim4`. Accept aptitude's recommendation to remove the conflicting packages.
```shell
# aptitude install autoconf automake libtool \
                   imagemagick libmagickcore-dev libmagickwand-dev memcached libmemcache-dev \
                   flex bzip2 ragel psmisc sendmail sendmail-bin
```
_screencap_



## 2. Create user account

2.1. Add new account.
```shell
# adduser danbooru2
```
_screencap_

2.2. Set bash as shell for the new user.
```shell
# chsh -s /bin/bash danbooru2
```

2.3. Add new group.
```shell
# addgroup wheel
```

2.4. Add root to the wheel group.
```shell
# usermod -G root,wheel root
```

2.5. Add the new user to the wheel group.
```shell
# usermod -G danbooru2,wheel danbooru2
```

2.6. Run `visudo`.
```shell
# visudo
```

2.7. Add the following line below.
```text
%wheel ALL=(ALL) ALL
```
_screencap_



## 3. Install PostgreSql
Debian Squeeze's repository has `postgresql-8.4` by default. However, the current Danbooru2 uses `postgresql-9.1`. It's up to the user to choose which Postgres version suits their needs. For completeness, we'll tackle both cases, steps 3.1 and 3.2 respectively.

3.1. Install Postgres 8.4
```shell
# aptitude install postgresql postgresql-contrib postgresql-client libpq-dev
```

* 3.1.1. Make a backup of the original client authentication configuration file.
```shell
# cp /etc/postgresql/8.4/main/pg_hba.conf /etc/postgresql/8.4/main/pg_hba.conf.orig
```

* 3.1.2. Set a shell variable.
```shell
# PG_HBA_FILE="/etc/postgresql/8.4/main/pg_hba.conf"
```

* 3.1.3. Type the following. **WARNING:** This will replace your current pg_hba.conf file.
```shell
# echo -e "local\t all\t\t postgres,danbooru2\t\t\t\t trust" > $PG_HBA_FILE
```

* 3.1.4. Append the file.
```shell
# echo -e "host\t all\t\t postgres,danbooru2\t\t 127.0.0.1/32\t trust" >> $PG_HBA_FILE
```

3.2. Install Postgres 9.1

* 3.2.1. Edit sources.list file using a text editor.
```shell
# nano -$ /etc/apt/sources.list
```

* 3.2.2. Add the line below or the backports equivalent on your mirror, save then exit.
```text
deb http://backports.debian.org/debian-backports squeeze-backports main contrib non-free
```

_screencap_


* 3.2.3. Update sources.
```shell
# aptitude update
```

* 3.2.4. Install the packages.
```shell
# aptitude -t squeeze-backports install postgresql-9.1 postgresql-contrib-9.1 libpq-dev
```

* 3.2.5. Make backup of pg_hba.conf of postgresql-9.1
```shell
# cp /etc/postgresql/9.1/main/pg_hba.conf /etc/postgresql/9.1/main/pg_hba.conf.orig
```

* 3.2.6. Set a shell variable.
```shell
# PG_HBA_FILE="/etc/postgresql/9.1/main/pg_hba.conf"
```

* 3.2.7. Type the following. **WARNING:** This will replace your current pg_hba.conf file.
```shell
# echo -e "local\t all\t\t postgres,danbooru2\t\t\t\t trust" > $PG_HBA_FILE
```

* 3.2.8. Append the file.
```shell
# echo -e "host\t all\t\t postgres,danbooru2\t\t 127.0.0.1/32\t trust" >> $PG_HBA_FILE
```

3.3. Restart all database servers.
```shell
# /etc/init.d/postgresql restart
```

3.4. Change login to postgres.
```shell
# su - postgres
```

3.5. Type psql.
```shell
$ psql
```

3.6. Create a new database account. This should match the name set in pg_hba.conf above.
```terminal
postgres=# CREATE USER danbooru2 WITH SUPERUSER CREATEDB;
```

3.7. Create database for the previous account. In this example, they share the same name.
```terminal
postgres=# CREATE DATABASE danbooru2 OWNER danbooru2;
```

3.8. Create a new procedural language.
```terminal
postgres=# CREATE LANGUAGE plpgsql;
```

3.9. Exit psql.
```terminal
postgres=# \q
```

3.10. Logout postgres. You can use `exit` too.
```shell
$ logout
```

3.11. Reload postgres.
```shell
# /etc/init.d/postgresql reload
```


## 4. Install a Ruby manager
Do this first before Ruby. It's strongly advised to use one to avoid potential problems. We'll discuss using `rbenv` and `rvm`. Select only one as they're not compatible with each other.

4.1. Install required packages.
```shell
# aptitude install build-essential openssl libssl-dev \
                   git-core libreadline6 libreadline6-dev zlib1g zlib1g-dev libncurses5-dev \
                   bison libyaml-dev libxml2-dev libxslt1-dev curl libcurl4-openssl-dev
```
_screencap_

4.2. Change directory to target user.
```shell
# cd /home/danbooru2/
```

4.3. Switch user account.
```shell
# su - danbooru2
```

4.4. Install `rbenv`

* 4.4.1. Clone rbenv.git to local user.
```shell
$ git clone git://github.com/sstephenson/rbenv.git .rbenv
```
_screencap_

* 4.4.2. Create the .bash_profile which is not installed by default. Create a backup first if you have one.
```shell
$ touch .bash_profile
```

* 4.4.3. Append .bash_profile with these lines.
```shell
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> .bash_profile
$ echo 'eval "$(rbenv init -)"' >> .bash_profile
```

* 4.4.4. Make a directory for plugins
```shell
$ mkdir .rbenv/plugins
```

* 4.4.5. Clone ruby-build.git to local user.
```shell
$ git clone git://github.com/sstephenson/ruby-build.git .rbenv/plugins/ruby-build
```
_screencap_

* 4.4.6. Restart shell.
```shell
$ exec bash -l
```

* 4.4.7. Install Ruby. Check the version Danbooru2 is using [here] [rbenv-version].
```shell
$ rbenv install 1.9.3-p327
```
_screencap_

* 4.4.8. Rebuild shim executables.
```shell
$ rbenv rehash
```

* 4.4.9. Set the global version.
```shell
$ rbenv global 1.9.3-p327
```

* 4.4.10. Create .gemrc file to configure gems. There should be none by default.
```shell
$ touch .gemrc
```

* 4.4.11. Prevents adding documentation of gems to save disk space.
```shell
$ echo 'install: --no-ri --no-rdoc' > .gemrc
$ echo 'update:  --no-ri --no-rdoc' >> .gemrc
```

* 4.4.12. Install `bundler` to manage Ruby application dependencies.
```shell
$ gem install bundler
```
_screencap_

* 4.4.13. Run this every time a new gem is installed.
```shell
$ rbenv rehash
```

4.5. Install `rvm`

* 4.5.1. Read more [here] [rvm installation].
```shell
$ \curl -#L https://get.rvm.io | bash -s stable --autolibs=3
```
_screencap_

* 4.5.2. Reload shell configuration.
```shell
$ source ~/.rvm/scripts/rvm
```

* 4.5.3. Run the line below to check dependency requirements.
```shell
$ rvm requirements
```
_screencap_

* 4.5.4. Install Ruby. Check the version Danbooru2 is using [here] [rbenv-version].
```shell
$ rvm install 1.9.3-p327
```

* 4.5.5. Use the installed ruby version as default.
```shell
$ rvm use 1.9.3-p327 --default
```

* 4.5.6. Create .gemrc file to configure gems. There should be none by default. Similar to 4.4.10.
```shell
$ touch .gemrc
$ echo 'install: --no-ri --no-rdoc' > .gemrc
$ echo 'update:  --no-ri --no-rdoc' >> .gemrc
```

* 4.5.7. Install `bundler` to manage Ruby application dependencies. Similar to 4.4.12.
```shell
$ gem install bundler
```
_screencap_

## 5. Generate secret token and key

5.1. Create a hidden directory. 
```shell
$ mkdir .danbooru2/
```

5.2. Generate random bytes of size 128.
```shell
$ openssl rand -base64 128 > .danbooru2/secret_token
$ openssl rand -base64 128 > .danbooru2/session_secret_key
```

5.3. Change file permissions to read and write for the current user only.
```shell
$ chmod 600 .danbooru2/secret_token
$ chmod 600 .danbooru2/session_secret_key
```

5.4. Return to root user.
```shell
$ exit
```

5.5. Change to root directory.
```shell
# cd /root/
```

## 6. Install nginx

6.1. Download signing key.
```shell
# curl http://nginx.org/keys/nginx_signing.key > nginx_signing.key
```

6.2. Add trusted key.
```shell
# apt-key add nginx_signing.key
```

6.3. Add the following line to /etc/apt/sources.list using a text editor.
```text
deb http://nginx.org/packages/debian/ squeeze nginx
```

6.4. Update packages.
```shell
# aptitude update
```

6.5. Install nginx.
```shell
# aptitude install nginx
```
_screencap_

6.6. Remove default conf files.
```shell
# rm -f /etc/nginx/conf.d/*.conf
```

6.7. Install init script links.
```shell
# update-rc.d -f nginx defaults
```

6.8. Copy conf file from github.
```shell
# curl -s https://raw.github.com/r888888888/danbooru/master/script/install/\
nginx.danbooru.conf > /etc/nginx/conf.d/danbooru2.conf
```

6.9. Replace `__hostname__` to local hostname.
```shell
# sed -i -e "s/__hostname__/$(hostname -f)/g" /etc/nginx/conf.d/danbooru2.conf
```

6.10. Replace instances of `danbooru` to `danbooru2`.
```shell
# sed -i -e "s/danbooru\./danbooru2\./g" /etc/nginx/conf.d/danbooru2.conf
```
_screencap_

6.11. Start the web server.
```shell
# /etc/init.d/nginx start
```

## 7. Setup logrotate

7.1. Open /etc/logrotate.conf with your text editor.
```shell
# nano /etc/logrotate.conf
```

7.2. Add the lines below and save.
```text
/var/www/danbooru2/current/log/production.log {
    daily
    rotate 3
    copytruncate
}
```
_screencap_



## 8. Clone Danbooru from GitHub

8.1. Change directory.
```shell
# cd /home/danbooru2/
```

8.2. Change user.
```shell
# su - danbooru2
```

8.3. Create directories.
```shell
$ mkdir -p apps/danbooru2/
```

8.4. Clone the git repository.
```shell
$ git clone git://github.com/r888888888/danbooru.git apps/danbooru2/
```


This ends the coverage of the [INSTALL.debian] [INSTALL.debian] script. However, you still need to configure several files and install other packages depending on the environment you will be running. More on this, later, maybe.



## 9. TODO
* Configuration and Deployment


[INSTALL.debian]: https://github.com/r888888888/danbooru/blob/master/INSTALL.debian
[Update Debian]: https://github.com/r888888888/danbooru/wiki/Danbooru-on-Debian-Squeeze-Guide#1-update-debian
[Create user account]: https://github.com/r888888888/danbooru/wiki/Danbooru-on-Debian-Squeeze-Guide#2-create-user-account
[Install PostgreSql]: https://github.com/r888888888/danbooru/wiki/Danbooru-on-Debian-Squeeze-Guide#3-install-postgresql
[Install a Ruby manager]: https://github.com/r888888888/danbooru/wiki/Danbooru-on-Debian-Squeeze-Guide#4-install-a-ruby-manager
[Generate secret token and key]: https://github.com/r888888888/danbooru/wiki/Danbooru-on-Debian-Squeeze-Guide#5-generate-secret-token-and-key
[Install nginx]: https://github.com/r888888888/danbooru/wiki/Danbooru-on-Debian-Squeeze-Guide#6-install-nginx
[Setup logrotate]: https://github.com/r888888888/danbooru/wiki/Danbooru-on-Debian-Squeeze-Guide#7-setup-logrotate
[Clone Danbooru from GitHub]: https://github.com/r888888888/danbooru/wiki/Danbooru-on-Debian-Squeeze-Guide#8-clone-danbooru-from-github
[TODO]: https://github.com/r888888888/danbooru/wiki/Danbooru-on-Debian-Squeeze-Guide#9-todo
[rbenv-version]: https://github.com/r888888888/danbooru/blob/master/.rbenv-version
[rvm installation]: https://rvm.io/rvm/install/