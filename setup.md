# Step-by-step setup for Commcare-HQ

This assumes a fresh install of Debian; standard setup is already performed: users, hostname, apt configuration, firewall, etc.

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
4. Build and install pghashlib from https://github.com/markokr/pghashlyyib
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

	Alias /static/ /srv/commcare/commcare-hq/staticfiles/

	ProxyPreserveHost On
	ProxyPass /static !
	ProxyPass /formplayer http://localhost:8080/
	ProxyPass /ws/ ws://localhost:8000/ws/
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

# Revision in use: 5480ab8ffaea10ec84e3b855c8525577f2712ec9 1/3/2018
$ git clone https://github.com/dimagi/formplayer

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
from __future__ import absolute_import
import os
####### Database config. This assumes Postgres ####### 

INTERNAL_IPS = ['127.0.0.1']
ALLOWED_HOSTS = ['*']
FORMPLAYER_URL = 'http://commcare.wddcp.com/formplayer'
SECRET_KEY = 'foobarbaz'
CSRF_SOFT_MODE = True
CSRF_COOKIE_HTTPONLY = False
RAVEN_CONFIG = {}

LOCAL_LOGGING_LOGGERS = {
        '': {
            'handlers': ['console', 'file'],
            'propagate': True,
            'level': 'DEBUG',
        },
        'django': {
            'handlers': ['console', 'file'],
            'level': 'DEBUG',
            'propagate': True,
            },
        }

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'commcare',
        'USER': 'commcare',
        'PASSWORD': '',
        'HOST': '',
        'PORT': '5432',
        'OPTIONS': {
            'sslmode': 'disable',
        },
        'TEST': {
            'SERIALIZE': False,
        },
    }
}


####### Couch Config ######
COUCH_DATABASES = {
    'default': {
        'COUCH_HTTPS': False,
        'COUCH_SERVER_ROOT': '127.0.0.1:5984',
        'COUCH_USERNAME': '',
        'COUCH_PASSWORD': '',
        'COUCH_DATABASE_NAME': 'commcarehq',
    },
}

### Public / Pre-login Site information
ENABLE_PRELOGIN_SITE = False

####### # Email setup ########
# email settings: these ones are the custom hq ones
EMAIL_LOGIN = None
EMAIL_PASSWORD = None
EMAIL_SMTP_HOST = "localhost"
EMAIL_SMTP_PORT = 25

# Print emails to console so there is no danger of spamming, but you can still get registration URLs
EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'
#EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'

ADMINS = (('HQ Dev Team', 'tincho@tincho.org'),)
BUG_REPORT_RECIPIENTS = ['tincho@tincho.org']
NEW_DOMAIN_RECIPIENTS = ['tincho@tincho.org']
EXCHANGE_NOTIFICATION_RECIPIENTS = ['tincho@tincho.org']

SERVER_EMAIL = 'webmaster@commcare.wddcp.com'  # the physical server emailing - differentiate if needed
DEFAULT_FROM_EMAIL = 'webmaster@commcare.wddcp.com'
SUPPORT_EMAIL = "webmaster@commcare.wddcp.com"
EMAIL_SUBJECT_PREFIX = '[commcarehq] '
SERVER_ENVIRONMENT = 'changeme' #Modify this value if you are deploying multiple environments of HQ to the same machine. Identify the target type of this running environment

####### Log/debug setup ########

DEBUG = True

# log directories must exist and be writeable!
LOG_HOME = "/srv/commcare/log"
LOG_FILE = "%s/%s" % (LOG_HOME, "commcare-hq.log")
COUCH_LOG_FILE = "%s/%s" % (LOG_HOME, "commcarehq.django.log")
DJANGO_LOG_FILE = "%s/%s" % (LOG_HOME, "commcarehq.django.log")
ACCOUNTING_LOG_FILE = "%s/%s" % (LOG_HOME, "commcarehq.accounting.log")
ANALYTICS_LOG_FILE = "%s/%s" % (LOG_HOME, "commcarehq.analytics.log")
UCR_TIMING_FILE = "%s/%s" % (LOG_HOME, "ucr.timing.log")
UCR_DIFF_FILE = "%s/%s" % (LOG_HOME, "ucr.diff.log")
UCR_EXCEPTION_FILE = "%s/%s" % (LOG_HOME, "ucr.exception.log")
NIKSHAY_DATAMIGRATION = "%s/%s" % (LOG_HOME, "nikshay_datamigration.log")
PRIVATE_SECTOR_DATAMIGRATION = "%s/%s" % (LOG_HOME, "private_sector_datamigration.log")
SOFT_ASSERTS_LOG_FILE = "%s/%s" % (LOG_HOME, "soft_asserts.log")


CELERY_SEND_TASK_ERROR_EMAILS = True
CELERY_PERIODIC_QUEUE = 'celery' # change this to something else if you want a different queue for periodic tasks
#CELERY_BROKER_URL = 'django://'  # default django db based
CELERY_BROKER_URL = 'redis://localhost:6379/1'
CELERY_FLOWER_URL = 'http://127.0.0.1:5555'
CELERY_RESULT_BACKEND = 'redis://localhost:6379/2'
# exec locally
CELERY_ALWAYS_EAGER = True
#CELERYD_FORCE_EXECV = True

####### Django Compressor ########

COMPRESS_ENABLED = False  # this will allow less.js to compile less files on the client side

####### Bitly ########

BITLY_LOGIN = None  # set to None to disable bitly app url shortening (useful offline) set to 'dimagi' if you are using the api key
BITLY_APIKEY = '*******'

####### Touchforms config - for CloudCare #######

XFORMS_PLAYER_URL = 'http://127.0.0.1:4444'

# email and password for an admin django user, such as one created with
# ./manage.py bootstrap <project-name> <email> <password>
TOUCHFORMS_API_USER = 'admin@example.com'
TOUCHFORMS_API_PASSWORD = 'password'

####### Misc / HQ-specific Config ########

DEFAULT_PROTOCOL = "http"  # or https
OVERRIDE_LOCATION = "http://commcare.wddcp.com/"

# Set to something like "192.168.1.5:8000" (with your IP address).
# See corehq/apps/builds/README.md for more information.
BASE_ADDRESS = 'commcare.wddcp.com'

PREVIEWER_RE = r'^.*@dimagi\.com$'

FORMTRANSLATE_TIMEOUT = 5
LOCAL_APPS = (
#    'django_coverage', # Adds `python manage.py test_coverage` (settings below)
#    'debug_toolbar',   # Adds a retractable panel to every page giving profiling & debugging info
#    'couchdebugpanel', # Adds couch info to said toolbar
#    'devserver',       # Adds improved dev server that also prints SQL on the console (for AJAX, etc, when you cannot use debug_toolbar)
#    'django_cpserver', # Another choice for a replacement server
#    'dimagi.utils',
#    'testapps.test_elasticsearch',
#    'testapps.test_pillowtop',
#    'django_fsm', # Adds the ability to generate state diagrams for models using django-fsm
    'kombu.transport.django', # required for celery
)

LOCAL_MIDDLEWARE = [
    # 'debug_toolbar.middleware.DebugToolbarMiddleware',
]

# prod settings
SOIL_DEFAULT_CACHE = "redis"

# reports cache
REPORT_CACHE = 'default'  # or e.g. 'redis'

redis_cache = {
    'BACKEND': 'django_redis.cache.RedisCache',
    'LOCATION': 'redis://127.0.0.1:6379/0',
    'OPTIONS': {},
}
CACHES = {
    'default': redis_cache,
    'redis': redis_cache,
}

# on both a local and a distributed environment this should be localhost
ELASTICSEARCH_HOST = 'localhost'
ELASTICSEARCH_PORT = 9200

# our production logstash aggregation
LOGSTASH_DEVICELOG_PORT = 10777
LOGSTASH_AUDITCARE_PORT = 10999
LOGSTASH_HOST = 'localhost'

LOCAL_PILLOWTOPS = {
#    'my_pillows': ['some.pillow.Class', ],
#    'and_more': []
}


from dev_settings import SHARED_DRIVE_ROOT, LOCAL_APPS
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
$ sudo rm /etc/supervisor/conf.d/prod_supervisor_elasticsearch.conf
$ sudo service supervisor reload
```
17. Log-in to the webserver and setup the project.
https://commcare.wddcp.com/