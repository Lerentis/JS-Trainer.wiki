# phpBB3 Docker Container

<!-- toc -->

<br>

The second part of the Application is a Docker-Container with the name js_trainer_phpbb. This Container will hold the phpBB Forum with an apache2 php5 configuration as base. PhpBB runs reportedly better with apache2 so we will not use nginx here. If you want to use another Webserver, feel free, It should work as well. The communication to the other Docker containers will be able via docker link. The container can easily be build and deployed by calling the included script in:

* [GIT ROOT]/docker/docker-phpbb/build_and_run.sh

Before you do this you should download PHPBB in the newsest version from [here](https://www.phpbb.com/downloads/) and extract it to a new folder in [GIT ROOT].

The script contains the following rules:

```
#!/bin/bash
docker build -t js_trainer_phpbb .
cd ../../phpBB3
MYPWD=$(pwd)
docker run -d -v $MYPWD:/var/www/html --name js_trainer_phpbb --link js_trainer_mysql:js_trainer_phpbb -e VIRTUAL_HOST=forum.test.org -d js_trainer_phpbb
```

It builds the docker container after the specified rules in the Dockerfile and deploys the container with the name:

* "js_trainer_phpbb"

After that inserts the volume which contains phpBB to

* /var/www/html

Which is the default web directory of the apache2 server.

Additionally we link this container with our previously built container "js_trainer_mysql" to ensure secure communication to the database.
As a final step here we set the environment variable VIRTUAL_HOST to a subdomain where our Forum should be listed by our [Reverse Proxy](js_trainer_reverse_proxy.md).


## Docker Specifications

The Docker Container is a modification of Dell's LAMP Server, with phpBB3.1.6 as the BlackBoard to be used.
Also we excluded the MySQL Database from this Docker Container to match our security concept, that a communication should be only possible via docker link.
If there is a newer version of phpBB, we will update the Dockerfile here in the repository. Of cause you can do it manually as well.

### Dockerfile

```
FROM dell/lamp-base:1.1

#Modified Version of Dells phpbb Dockerfile without MySQL and on a newer version
MAINTAINER Tobias Trabelsi <Tobias.Trabelsi@HS-Bochum.de>

# Update existing packages.
RUN apt-get update

# Install packages
RUN DEBIAN_FRONTEND=noninteractive \
    apt-get -y install \
        php5-gd \
        imagemagick \
        wget \
        unzip
        
# Clean package cache
RUN apt-get -y clean && rm -rf /var/lib/apt/lists/*

# Add scripts.
COPY run.sh /run.sh
RUN chmod 755 /*.sh

# Prepare phpBB (which is installed in the run.sh script).
RUN wget https://www.phpbb.com/files/release/phpBB-3.1.6.zip
RUN unzip phpBB-3.1.6.zip
RUN rm -fr /var/www/html/*
RUN mv phpBB3/* /var/www/html/

# Add volumes for the application
VOLUME  ["/var/www/html"]

# Expose http and https
EXPOSE 80 443
```
### Run Script

The run.sh script basically only fixes permissions and starts the webserver via supervisord. In this case there is no supervisord.conf necessary, because it is handled in the base Container from Dell. 


```
#!/bin/bash

APPLICATION_HOME="/var/www/html"

cd $APPLICATION_HOME
for files in config.php cache files store images/avatars/upload/; \
do chmod 777 $files; done

cd /var/www
chown -R www-data:www-data html

exec supervisord -n
```

## Install phpBB3

After successfully building this container, you can open a browser of your choice and begin with the installation procedure of phpBB3.
The following settings are recommended:

* Database
 * Server: js_trainer_mysql
   * Docker link creates a new Virtual Network and binds it in the hosts file of the container
 * Port: 3306 (Default)
 * Database User: root
 * Password: **YOUR ROOT PASSWORD**
 * Database Name: phpbb
 * Database Prefix: _phpbb
 [//]: # "Insert Images of Installation" 
* Security
  * Please make sure to use https in the configuration and provide a valid server certificate
    * If you don't have one, take a look at [let's encrypt](https://letsencrypt.org/).
* Coockie Range
    * To ensure a global session between the Forum and the [Web-Application](js_trainer_nginx.md), set the coockie-range to include both subdomains. 

With this finished we have to look back at our [Database container](js_trainer_mysql.md# Modifications after js_trainer_phpbb) to provide a new table that refers to some foreign keys from the phpBB installation.
