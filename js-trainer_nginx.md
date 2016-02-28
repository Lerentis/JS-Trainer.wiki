# Nginx Docker Container

<!-- toc -->

<br>

The main part of the Application is a Docker-Container with the name js_trainer_nginx. It contains an nginx web-server with a running php5 environment. The container can easily be build and deployed by calling the included script in

* [GIT ROOT]/docker/docker-nginx/build_and_run.sh

The script contains the following rules:

``` 
#!/bin/bash
docker build -t js_trainer_nginx .
cd ../../
MYPWD=$(pwd)
docker run --name js_trainer_nginx -v $MYPWD/website:/usr/share/nginx/html -v $MYPWD/phpBB3:/usr/share/phpBB3 --link js_trainer_mysql:js_trainer_nginx -e VIRTUAL_HOST=trainer.test.org -d js_trainer_nginx
```

It builds the docker container after the specified rules in the Dockerfile and deploys the container with the name:

* "js_trainer_nginx"

After that we inserts the volume which contains the web-application to 

* /usr/share/nginx/html

Which is the default web directory of a nginx server.

For our Web-Application to work we also need some files from phpBB3, because we ant to have a unified session and account management, which we have settled on top of phpBB.
So we insert our second volume here as well to:

* /usr/share/phpBB3

Additionally we link this container with our previously built container "js_trainer_mysql" to ensure secure communication to the database.
As a final step here we fill the environment variable "VIRTUAL_HOST" with a string of a domain, or better a subdomain, where our [Reverse Proxy](js_trainer_reverse_proxy.md) will list it. 

## Docker Specifications

The Dockerfile is the configuration file after which the docker container is build.
It is written with comments to better understand the separated commands. <br>
If you don't want to read the file on your own; here are the specifications:

* Ubuntu 14.04 
    * Base Image
* supervisor 
    * For process control
* nginx 
    * latest nginx web-server
* php5-fpm 
    * better implementation of fast cgi
* php-apc 
    * open and improved php cache 
* php5-curl 
    * curl support
* php5-gd 
    * media support
* php5-intl 
    * encoding
* php5-mcrypt 
    * crypto library 
* php5-memcache 
    * database cache
* php5-sqlite 
    * driver for sqlite
* php5-tidy 
    * for cleaning html-functions
* php5-xmlrpc 
    * rpc communication
* php5-xsl 
    * XSL support 
* php5-pgsql 
    * driver for postgresql
* php5-mongo 
    * driver for mongodb
* php5-mysqlnd 
    * native driver for mysql
* pwgen
    * generating passwords

There are some tweaks to enable full php5 support in nginx as well as a startup script. Only change them if needed and read carefully before. <br>

### Dockerfile
```
FROM ubuntu:14.04.2

#Slimed docker container based on Ric Harvey <ric@ngineered.co.uk> 's work
MAINTAINER Tobias Trabelsi<Tobias.Trabelsi@HS-Bochum.de>

# Surpress Upstart errors/warning
RUN dpkg-divert --local --rename --add /sbin/initctl
RUN ln -sf /bin/true /sbin/initctl

# Let the conatiner know that there is no tty
ENV DEBIAN_FRONTEND noninteractive

# Update base image
# Add sources for latest nginx
# Install software requirements
RUN apt-get update && \
apt-get install -y software-properties-common && \
nginx=stable && \
add-apt-repository ppa:nginx/$nginx && \
apt-get update && \
apt-get upgrade -y && \
BUILD_PACKAGES="supervisor nginx php5-fpm php-apc php5-curl php5-gd php5-intl php5-mcrypt php5-memcache php5-sqlite php5-tidy php5-xmlrpc php5-xsl php5-pgsql php5-mongo php5-mysqlnd pwgen" && \
apt-get -y install $BUILD_PACKAGES && \
apt-get remove --purge -y software-properties-common && \
apt-get autoremove -y && \
apt-get clean && \
apt-get autoclean && \
echo -n > /var/lib/apt/extended_states && \
rm -rf /var/lib/apt/lists/* && \
rm -rf /usr/share/man/?? && \
rm -rf /usr/share/man/??_*

# tweak nginx config
RUN sed -i -e"s/worker_processes  1/worker_processes 5/" /etc/nginx/nginx.conf && \
sed -i -e"s/keepalive_timeout\s*65/keepalive_timeout 2/" /etc/nginx/nginx.conf && \
sed -i -e"s/keepalive_timeout 2/keepalive_timeout 2;\n\tclient_max_body_size 100m/" /etc/nginx/nginx.conf && \
echo "daemon off;" >> /etc/nginx/nginx.conf

# tweak php-fpm config
RUN sed -i -e "s/;cgi.fix_pathinfo=1/cgi.fix_pathinfo=0/g" /etc/php5/fpm/php.ini && \
sed -i -e "s/upload_max_filesize\s*=\s*2M/upload_max_filesize = 100M/g" /etc/php5/fpm/php.ini && \
sed -i -e "s/post_max_size\s*=\s*8M/post_max_size = 100M/g" /etc/php5/fpm/php.ini && \
sed -i -e "s/;daemonize\s*=\s*yes/daemonize = no/g" /etc/php5/fpm/php-fpm.conf && \
sed -i -e "s/;catch_workers_output\s*=\s*yes/catch_workers_output = yes/g" /etc/php5/fpm/pool.d/www.conf && \
sed -i -e "s/pm.max_children = 5/pm.max_children = 9/g" /etc/php5/fpm/pool.d/www.conf && \
sed -i -e "s/pm.start_servers = 2/pm.start_servers = 3/g" /etc/php5/fpm/pool.d/www.conf && \
sed -i -e "s/pm.min_spare_servers = 1/pm.min_spare_servers = 2/g" /etc/php5/fpm/pool.d/www.conf && \
sed -i -e "s/pm.max_spare_servers = 3/pm.max_spare_servers = 4/g" /etc/php5/fpm/pool.d/www.conf && \
sed -i -e "s/pm.max_requests = 500/pm.max_requests = 200/g" /etc/php5/fpm/pool.d/www.conf

# fix ownership of sock file for php-fpm
RUN sed -i -e "s/;listen.mode = 0660/listen.mode = 0750/g" /etc/php5/fpm/pool.d/www.conf && \
find /etc/php5/cli/conf.d/ -name "*.ini" -exec sed -i -re 's/^(\s*)#(.*)/\1;\2/g' {} \;

# nginx site conf
RUN rm -Rf /etc/nginx/conf.d/* && \
rm -Rf /etc/nginx/sites-available/default && \
mkdir -p /etc/nginx/ssl/
ADD ./nginx-site.conf /etc/nginx/sites-available/default.conf
RUN ln -s /etc/nginx/sites-available/default.conf /etc/nginx/sites-enabled/default.conf

# Supervisor Config
ADD ./supervisord.conf /etc/supervisord.conf

# Start Supervisord
ADD ./start.sh /start.sh
RUN chmod 755 /start.sh

# Prepare Volumes
RUN mkdir /usr/share/phpBB3

# Setup Volume
VOLUME ["/usr/share/nginx/html"]
VOLUME ["/usr/share/phpBB3"]

# change user:group to www-data
RUN chown -Rf www-data:www-data /usr/share/nginx/html/

# Expose Ports
EXPOSE 443
EXPOSE 80

CMD ["/bin/bash", "/start.sh"]

```

### Supervisor

To further configure that start-up behavior of this docker container, please have a look at the supervisor.conf file located in

* [GIT ROOT]docker/docker-nginx/supervisord.conf

For further inside on the configuration see the code documentation or the guides at [the Supervisor website](http://supervisord.org/).

```
[unix_http_server]
file=/tmp/supervisor.sock   ; (the path to the socket file)

[supervisord]
logfile=/tmp/supervisord.log ; (main log file;default $CWD/supervisord.log)
logfile_maxbytes=50MB        ; (max main logfile bytes b4 rotation;default 50MB)
logfile_backups=10           ; (num of main logfile rotation backups;default 10)
loglevel=info                ; (log level;default info; others: debug,warn,trace)
pidfile=/tmp/supervisord.pid ; (supervisord pidfile;default supervisord.pid)
nodaemon=false               ; (start in foreground if true;default false)
minfds=1024                  ; (min. avail startup file descriptors;default 1024)
minprocs=200                 ; (min. avail process descriptors;default 200)
user=root		     ;

; the below section must remain in the config file for RPC
; (supervisorctl/web interface) to work, additional interfaces may be
; added by defining them in separate rpcinterface: sections
[rpcinterface:supervisor]
supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

[supervisorctl]
serverurl=unix:///tmp/supervisor.sock ; use a unix:// URL  for a unix socket

[program:php5-fpm]
command=/usr/sbin/php5-fpm -c /etc/php5/fpm
autostart=true
autorestart=true
priority=5

[program:nginx]
command=/usr/sbin/nginx
autostart=true
autorestart=true
priority=10
stdout_events_enabled=true
stderr_events_enabled=true

```