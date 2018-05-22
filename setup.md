# Step-by-step setup for Commcare-HQ

This assumes a fresh install of Debian stretch (current stable); standard setup is already performed: users, hostname, apt configuration, firewall, etc.

## System setup and dependencies

1. Add Ubuntu/xenial repositories, adjust apt configuration:
```
$ sudo apt install ubuntu-archive-keyring 

$ cat /etc/apt/sources.list
deb http://cdn-aws.deb.debian.org/debian stretch main contrib non-free
deb http://security.debian.org/debian-security stretch/updates main contrib non-free
deb http://cdn-aws.deb.debian.org/debian stretch-updates main contrib non-free

deb http://archive.ubuntu.com/ubuntu xenial main universe

$ cat /etc/apt/preferences
Package: *
Pin: release n=xenial
Pin-Priority: 50

$ cat /etc/apt/apt.conf.d/02recommends 
APT::Install-Recommends "False";
```
2. Install extra needed packages, servers and development libraries:
```
$ sudo apt install git couchdb redis-server postgresql elasticsearch \
  zookeeper zookeeperd default-jdk-headless supervisor apache2 dehydrated \
  dehydrated-apache2 virtualenv gcc python-dev libxml2-dev libxslt1-dev \
  libz-dev libpq-dev libffi-dev postfix
```
3. Build and install kafka from https://github.com/EnvisionX/kafka-debian
```
$ sudo dpkg -i kafka_0.11.0.1-1_all.deb
```
4. Build and install pghashlib from https://github.com/TheTincho/pghashlib (fork of https://github.com/markokr/pghashlib)
```
$ sudo dpkg -i postgresql-9.6-pghashlib_1.1-2_amd64.deb 
```
5. Install npm and bower
```
$ sudo apt install npm
$ sudo npm -g install bower
```
6. Correct nodejs patch in bower script
```
--- /tmp/bower	2018-04-09 12:20:41.291258051 +0000
+++ /usr/local/bin/bower	2018-04-09 11:50:04.646010027 +0000
@@ -1,3 +1,3 @@
-#!/usr/bin/env node
+#!/usr/bin/env nodejs
 
 require('../lib/bin/bower');
```

## Setup Apache and certificates

1. Configure dehydrated and get letsencrypt certificates.
```
$ echo commcare.wddcp.com | sudo tee /etc/dehydrated/domains.txt
$ sudo a2enconf dehydrated 
$ sudo service apache2 restart
$ sudo dehydrated -c
```
2. Configure apache to serve commcare using the newly created certificate.
```
$ sudo tee /etc/apache2/sites-available/commcare.wddcp.com.conf <<END
END
$ sudo a2ensite commcare.wddcp.com.conf 
$ sudo a2dissite 000-default.conf
$ sudo a2enmod rewrite 
$ sudo a2enmod ssl
$ sudo a2enmod proxy_http
$ sudo a2enmod proxy_wstunnel
$ sudo service apache2 restart
```

## Configure data bases.

1. Enable elasticsearch:
```
$ sudo vi /etc/default/elasticsearch
$ sudo service elasticsearch start
```
2. Create a CouchDB database
```
$ curl -X PUT http://localhost:5984/commcare
```
3. Create a PostgreSQL DB:
```
$ sudo -upostgres createuser commcare
$ sudo -upostgres createdb -O commcare commcare
```
4. Enable pghashlib manually on the DB, as the commcare user won't have permissions.
```
$ sudo -upostgres psql -c 'CREATE EXTENSION IF NOT EXISTS hashlib;' commcare
```

## Download and setup commcare-hq.

1. Create the commcare system user, and download sources.
```
$ sudo adduser --system --home /srv/commcare  --group commcare
$ sudo -u commcare bash
$ cd /srv/commcare

# Revision in use: 4e9d29d37695f1c9e75a32cacdb14ce8ca9414a5 28/2/2018
$ git clone https://github.com/dimagi/commcare-hq

# This repo is deprecated, but the code seems to still depend on it.
# Revision in use: f6537d991cc7d5e9fc99cf164ca260a1d74a653f 1/1/2018
$ git clone https://github.com/dimagi/commcare-hq-deploy

$ cd /srv/commcare/commcare-hq
$ git submodule update --depth 5 --init --recursive
```
2. Create python virtualenv
```
$ cd /srv/commcare
$ virtualenv .
```
3. Edit `prod-requirements.txt` to relax version dependencies, as these are not satisfiable:
```
--- a/requirements/prod-requirements.txt
+++ b/requirements/prod-requirements.txt
@@ -1,6 +1,5 @@
-flower==0.8.4
+flower>=0.8.4
 newrelic
-errand-boy==0.3.8
-setproctitle==1.1.9
-uWSGI==2.0.11.2
-ipython==5.2.2
+errand-boy>=0.3.8
+setproctitle>=1.1.9
+uWSGI>=2.0.11.2
```
4. Install `python-six` in advance, as some packages fail to build otherwise:
```
$ ./bin/pip install --no-binary :all: six
```
5. Build and install some broken packages individually:
```
$ ./bin/pip install --no-binary :all: git+https://github.com/dimagi/quickcache.git
$ ./bin/pip install --no-binary :all: git+https://github.com/greyside/errand-boy
```
6. Install the rest of the dependencies:
```
$ ./bin/pip install --no-binary :all: -r commcare-hq/requirements/requirements.txt -r commcare-hq/requirements/prod-requirements.txt 
```
7. Add missing requirement.
```
$ ./bin/pip install --no-binary :all: django-extensions==1.7.7
```
8. Install JavaScript dependencies.
```
$ cd /srv/commcare/commcare-hq/
$ bower install
```
9. Create `localsettings.py`:
```
$ cat > localsettings.py <<END
END
```
10. Enter python virtualenv.
```
$ . /srv/commcare/bin/activate
```
11. Populate the database, create Kafka topics, pre-index pillowtops, collect static files, etc:
```
$ cd /srv/commcare/commcare-hq/
$ ./manage.py sync_couch_views
$ ./manage.py create_kafka_topics
$ CCHQ_IS_FRESH_INSTALL=1 ./manage.py migrate --noinput
$ ./manage.py compilejsi18n

$ ./manage.py ptop_preindex
$ ./manage.py ptop_es_manage --flip_all_aliases
$ ./manage.py collectstatic --noinput
```
13. Create super-user.
```
$ ./manage.py make_superuser tincho@tincho.org
```
14. Fix symlink to deployment templates.
```
$ ln -s ../../commcare-hq-deploy/ deployment/commcare-hq-deploy
```
15. Generate config files for `supervisor`.
```
$ for i in $(cd deployment/commcare-hq-deploy/fab/services/templates/; ls); do ./manage.py make_supervisor_conf --conf_file $i --conf_destination /srv/commcare/services/supervisor --params '{"project": "commcarehq", "environment": "prod", "code_current": "/srv/commcare/commcare-hq", "django_bind": "127.0.0.1", "django_port": 8000, "flower_port": 5555, "log_dir":"/srv/commcare/log", "virtualenv_current":"/srv/commcare", "sudo_user": "commcare", "celery_params": {"concurrency": 1}}'; done
```
16. Enable supervisor tasks (except ES).
```
$ ln -s /srv/commcare/services/supervisor/prod_*.conf /etc/supervisor/conf.d/
# Remove useless service.
$ sudo rm /etc/supervisor/conf.d/prod_supervisor_elasticsearch.conf
# Websockets do not seem to work for now.
$ sudo rm /etc/supervisor/conf.d/prod_supervisor_websockets.conf
$ sudo service supervisor reload
```
**Note**: More tweaks are needed here, these scripts are very messy and it is not clear how to configure them. In particular pillow-tops and celery queues might need more care.

17. Log-in to the webserver and setup the project.
https://commcare.wddcp.com/

## Download and setup formplayer

1. Clone repositories.
```
$ sudo -u commcare bash
$ cd /srv/commcare

# Revision in use: 5480ab8ffaea10ec84e3b855c8525577f2712ec9 1/3/2018
$ git clone https://github.com/dimagi/formplayer

$ cd /srv/commcare/formplayer
$ git submodule update --init --recursive
```
2. Build the application.
```
$ ./gradlew build
```
3. Create and edit configuration.
```
$ cp config/application.example.properties config/application.properties
```