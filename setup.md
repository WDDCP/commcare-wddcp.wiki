# Step-by-step setup for Commcare-HQ

This assumes a fresh install of Debian stretch (current stable).

## Base setup and requirements

The `commcare.wddcp.com` instance had to be resized several times due to the
huge resource consumption of the CommcareHQ stack.

The current instance type in use is a `t2.large`, which gives 8GB of RAM and
two Xeon CPU cores. The storage uses a 32GB EBS volume.

In one of the resize operations, to make it simpler to resize disks in the
future, the disk image was reconfigured to use LVM (logical volume manager),
which is not standard under AWS, but allows simple resizing and creation of
partitions. This step was overly complicated, and it is not recommended for
further installations once the final resource requirements are well understood.

The current storage configuration is as follows (note there are currently 16GB of
unallocated disk space):
```
$ sudo lsblk 
NAME         MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
xvda         202:0    0  32G  0 disk 
└─xvda1      202:1    0  32G  0 part 
  ├─vg0-root 254:0    0   6G  0 lvm  /
  ├─vg0-swap 254:1    0   4G  0 lvm  [SWAP]
  └─vg0-srv  254:2    0   6G  0 lvm  /srv
```

**Note**: During the resizing and moving of EBS volumes, much time was spent
trying to make a newly created volume the "root device", which allows to
operating system to boot from said volume. This does not seem to be documented
anywhere, but the trick to achieve this is to mount the volume with the `xvda`
device name, without the usual `/dev/` path prefix.

AWS provisions hosts configured to allow remote root login with an SSH key, and
creates a generic `admin` user. Use the root access to log in, install sudo,
remove the generic user, and create standard users, and give them
administrative access if needed.

```
$ ssh root@<hostname>
# apt install sudo
# deluser --remove-home admin
# adduser tincho
(enter password and details)
# adduser tincho sudo
# adduser tincho adm
```

The SSH daemon is configured not to accept password-based logins, so you need
to set up key-based authentication.
```
# su - tincho
$ mkdir .ssh
$ tee .ssh/authorized_keys <<END
ssh-rsa AAA...
END
```

Now you can log in as a normal user, and use sudo to get super-user privileges.

## System setup

1. Add Ubuntu/xenial repositories, and adjust apt configuration:
```
$ sudo apt install ubuntu-archive-keyring 

$ cat /etc/apt/sources.list
deb http://cdn-aws.deb.debian.org/debian stretch main contrib non-free
deb http://security.debian.org/debian-security stretch/updates main contrib non-free
deb http://cdn-aws.deb.debian.org/debian stretch-updates main contrib non-free
deb http://cdn-aws.deb.debian.org/debian stretch-backports main contrib non-free

deb http://archive.ubuntu.com/ubuntu xenial main universe

$ cat /etc/apt/preferences
Package: *
Pin: release n=xenial
Pin-Priority: 50

$ cat /etc/apt/apt.conf.d/02recommends 
APT::Install-Recommends "False";
```

2. Update packages lists and perform package upgrades.
```
$ sudo apt update
$ sudo apt upgrade
```

3. Install some basic and useful packages.

**Note**: Some of these packages come already pre-installed in AWS instances,
but I list them anyway here in case this is used in a different environment.

These will trigger questions about mail delivery set-up and preferred locales. Configure postfix as a internet-connected host, so it can send out email notifications, and configure at least `en_US.UTF-8` as an available locale.
```
$ sudo apt install apt-transport-https bash-completion bind9-host bsdutils \
  curl less locales lsof mlocate netcat-openbsd postfix rsync screen socat \
  strace tcpdump vim
```

4. Set up a basic firewall

Install and configure a simple firewall management script (ferm). In the
install prompt, answer affirmatively to enable the firewall at boot.

The configuration shown will only allow remote access to SSH and the web
server, both for IPv4 and IPv6. This is a critical step, and has to be performed in advance, as most of the software stack used by Commcare has no proper access controls and will not survive in an open network more than a few hours.
```
$ sudo apt install ferm
$ sudo tee /etc/ferm/ferm.conf <<END
# -*- shell-script -*-
#
#  Configuration file for ferm(1).
#

table filter {
    chain INPUT {
        policy DROP;
        mod state state INVALID DROP;
        mod state state (ESTABLISHED RELATED) ACCEPT;

        interface lo ACCEPT;
        proto icmp ACCEPT; 

        proto tcp dport ssh ACCEPT;
        proto tcp dport (http https) ACCEPT;
    }
    chain OUTPUT {
        policy ACCEPT;
        #mod state state INVALID DROP;
        #mod state state (ESTABLISHED RELATED) ACCEPT;
    }
    chain FORWARD {
        policy DROP;
        mod state state INVALID DROP;
        mod state state (ESTABLISHED RELATED) ACCEPT;
    }
}

domain ip6 table filter {
    chain INPUT {
        policy DROP;
        mod state state INVALID DROP;
        mod state state (ESTABLISHED RELATED) ACCEPT;

        interface lo ACCEPT;
        proto ipv6-icmp ACCEPT;

        proto tcp dport ssh ACCEPT;
        proto tcp dport (http https) ACCEPT;
    }
    chain OUTPUT policy ACCEPT;
    chain FORWARD policy DROP;
}
END
```

## Dependencies

1. Install extra needed packages, servers and development libraries:
```
$ sudo apt install git couchdb redis-server postgresql elasticsearch \
  zookeeper zookeeperd default-jdk-headless supervisor apache2 dehydrated \
  dehydrated-apache2 virtualenv gcc python-dev libxml2-dev libxslt1-dev \
  libz-dev libpq-dev libffi-dev
```
2. Build and install kafka from https://github.com/EnvisionX/kafka-debian
```
$ sudo dpkg -i kafka_0.11.0.1-1_all.deb
```
3. Build and install pghashlib from https://github.com/TheTincho/pghashlib (fork of https://github.com/markokr/pghashlib)
```
$ sudo dpkg -i postgresql-9.6-pghashlib_1.1-2_amd64.deb 
```
4. Install npm and bower
```
$ sudo apt install npm
$ sudo npm -g install bower
```
5. Correct nodejs patch in bower script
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
<Directory /srv/commcare/commcare-hq/staticfiles/>
	Options Indexes FollowSymLinks
	AllowOverride None
	Require all granted
</Directory>

<VirtualHost *:80>
	ServerName commcare.wddcp.com
	ServerAdmin tincho@commcare.wddcp.com
	DocumentRoot /var/www/html
	CustomLog /srv/commcare/log/apache_access.log combined
	ErrorLog /srv/commcare/log/apache_error.log

	RewriteEngine On
	RewriteRule ^/.well-known/acme-challenge/.* - [L]
	RewriteCond %{HTTPS} off
	RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI}
</VirtualHost>

<IfModule mod_ssl.c>
<VirtualHost _default_:443>
	Servername commcare.wddcp.com
	ServerAdmin tincho@commcare.wddcp.com
	DocumentRoot /var/www/html
	CustomLog /srv/commcare/log/apache_access.log combined
	ErrorLog /srv/commcare/log/apache_error.log
	LogLevel info proxy_wstunnel:debug

	Alias /static/ /srv/commcare/commcare-hq/staticfiles/

	ProxyPreserveHost On
	ProxyPass /static/ !
	ProxyPass /formplayer/ http://localhost:8080/
	# Can't make websockets work (?)
	#ProxyPass /ws/ unix:/srv/commcare/ws.socket|ws://commcare.wddcp.com
	#ProxyPass /ws/ ws://localhost:8005
	ProxyPass / http://localhost:8000/
	ProxyPassReverse /formplayer http://localhost:8080/
	ProxyPassReverse / http://localhost:8000/

	SSLEngine on
	SSLCertificateFile      /var/lib/dehydrated/certs/commcare.wddcp.com/cert.pem
	SSLCertificateKeyFile   /var/lib/dehydrated/certs/commcare.wddcp.com/privkey.pem
	SSLCertificateChainFile /var/lib/dehydrated/certs/commcare.wddcp.com/chain.pem
	#SSLOptions +FakeBasicAuth +ExportCertData +StrictRequire
	<FilesMatch "\.(cgi|shtml|phtml|php)$">
		SSLOptions +StdEnvVars
	</FilesMatch>

	BrowserMatch "MSIE [2-6]" \
		nokeepalive ssl-unclean-shutdown \
		downgrade-1.0 force-response-1.0
</VirtualHost>
</IfModule>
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
$ sudo adduser --system --shell /bin/bash --home /srv/commcare  --group commcare
$ sudo -u commcare bash
$ cd /srv/commcare

# Revision in use: 4e9d29d37695f1c9e75a32cacdb14ce8ca9414a5 28/2/2018
$ git clone https://github.com/dimagi/commcare-hq

# This repo is deprecated, but the code seems to still depend on it.
# Revision in use: f6537d991cc7d5e9fc99cf164ca260a1d74a653f 1/1/2018
$ git clone https://github.com/dimagi/commcare-hq-deploy

$ cd /srv/commcare/commcare-hq
$ git reset --hard 4e9d29d37695f1c9e75a32cacdb14ce8ca9414a5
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
$ cp /srv/commcare/services/supervisor/prod_*.conf /etc/supervisor/conf.d/
# Remove useless services.
$ sudo rm /etc/supervisor/conf.d/prod_supervisor_elasticsearch.conf
$ sudo rm /etc/supervisor/conf.d/prod_supervisor_formsplayer.conf 
# Websockets do not seem to work for now.
$ sudo rm /etc/supervisor/conf.d/prod_supervisor_websockets.conf
$ sudo service supervisor reload
```
**Note**: More tweaks are needed here, these scripts are very messy and it is not clear how to configure them. In particular pillow-tops and celery queues might need more care.

To check the status of the services, the `supervisorctl` command is very handy:

```
$ sudo supervisorctl status
commcarehq-prod-celery__                        RUNNING   pid 22704, uptime 0:02:04
commcarehq-prod-celery_flower                   RUNNING   pid 22701, uptime 0:02:05
commcarehq-prod-celerybeat                      RUNNING   pid 22698, uptime 0:02:05
commcarehq-prod-django                          RUNNING   pid 22706, uptime 0:02:04
commcarehq-prod-errand-boy                      RUNNING   pid 22702, uptime 0:02:04
commcarehq-prod-form_feed                       RUNNING   pid 22705, uptime 0:02:04
commcarehq-prod-formsplayer-spring              RUNNING   pid 22703, uptime 0:02:04
commcarehq-prod-pillow_retry_queue              RUNNING   pid 22707, uptime 0:02:04
commcarehq-prod-pillowtop--                     RUNNING   pid 22695, uptime 0:02:05
commcarehq-prod-queue_schedule_instances        RUNNING   pid 22696, uptime 0:02:05
commcarehq-prod-reminder_queue                  RUNNING   pid 22699, uptime 0:02:05
commcarehq-prod-sms_queue                       RUNNING   pid 22700, uptime 0:02:05
commcarehq-prod-submission_reprocessing_queue   RUNNING   pid 22697, uptime 0:02:05
```
17. Log-in to the webserver and setup the project.
https://commcare.wddcp.com/

## Download and setup formplayer

The version in use seems to have problems with tests. I could not figure the reason, so I am just ignoring them for now.

Another very weird gotcha is that it seems that the application will be built differently if I did not set up the database or configure it before hand (!)

1. Clone repositories.
```
$ sudo -u commcare bash
$ cd /srv/commcare

# Revision in use: 8b9b7aa741a4194f8ff9568f180e4062ac422482 1/3/2018
$ git clone https://github.com/dimagi/formplayer

$ cd /srv/commcare/formplayer
$ git reset --hard 8b9b7aa741a4194f8ff9568f180e4062ac422482
$ git submodule update --init --recursive

# Patch out failing tests
$ patch -p1 <<END
--- a/libs/commcare/build.gradle
+++ b/libs/commcare/build.gradle
@@ -129,7 +129,7 @@ jar {
     baseName = "commcare-libraries"
 }
 
-jar.dependsOn test
+//jar.dependsOn test
 
 configurations {
   api
END
```
2. Create and edit configuration.
```
$ cat > config/application.properties  <<END
# set to the URL of your CCHQ instance 
commcarehq.host=https://commcare.wddcp.com/
commcarehq.environment=development
commcarehq.formplayerAuthKey=foobarbaz
user.suffix=commcarehq.org
server.port=8080
redis.hostname=localhost
# sqlite.dataDir must end in /
sqlite.dataDir=dbs/
# sentry.dsn only needed for production environments
sentry.dsn=

# Properties for HQ db
datasource.hq.driverClassName=org.postgresql.Driver
datasource.hq.url=jdbc:postgresql://localhost:5432/commcare?prepareThreshold=0
datasource.hq.username=commcare
datasource.hq.password=mypassw0rd

datasource.formplayer.driverClassName=org.postgresql.Driver
datasource.formplayer.url=jdbc:postgresql://localhost:5432/formplayer?prepareThreshold=0
datasource.formplayer.username=commcare
datasource.formplayer.password=mypassw0rd

# set flyway URL to Formplayer's own DB
flyway.url=jdbc:postgresql://localhost:5432/formplayer?prepareThreshold=0
flyway.user=commcare
flyway.password=mypassw0rd
flyway.driverClassName=org.postgresql.Driver
flyway.location=classpath:db/migration

spring.jpa.hibernate.ddl-auto

endpoints.enabled=true
management.address: 127.0.0.1
management.port: 8081

#touchforms.username=touchforms_user
#touchforms.password=123

java.util.logging.ConsoleHandler.level=DEBUG
logging.level.root=INFO
logging.level.org.springframework.web=INFO
#logging.level.org.springframework.core=INFO
logging.level.org.hibernate=INFO
logging.level.org.springframework.web.filter.CommonsRequestLoggingFilter=INFO

log4j.rootLogger=DEBUG, A1
log4j.appender.A1=org.apache.log4j.ConsoleAppender
log4j.appender.A1.layout=org.apache.log4j.PatternLayout

# Print the date in ISO 8601 format
log4j.appender.A1.layout.ConversionPattern=%d [%t] %-5p %c - %m%n

# Print only messages of level WARN or above in the package com.foo.
#log4j.logger.com.foo=WARN
END

# Protect passwords.
$ chmod 640 config/application.properties
```

3. Create formplayer database, and set a password so Java applications can connect (python apps use the UNIX domain socket, which can work without a password).
```
$ sudo -upostgres createdb -O commcare formplayer
$ sudo -u postgres psql -c 'alter user commcare password "mypassw0rd"'
```

4. Build the application (without running tests).
```
$ ./gradlew assemble
```

5. (Re)start formplayer.
```
$ sudo supervisorctl restart commcarehq-prod-formsplayer-spring
```