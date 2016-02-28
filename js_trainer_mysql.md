# MySQL Docker Container

<!-- toc -->

<br>

The first part of the Application is a Docker-Container with the name js_trainer_mysql. It contains a mysql Database, that will be used by phpBB as well as our WebApplication. To ensure a secure communication we don't expose any ports of our Database. The communication will be able via docker link. The container can easily be build and deployed by calling the included script in:

* [GIT ROOT]/docker/docker-mysql/build_and_run.sh

The script contains the following rules:

**!!! PLEASE CHANGE THE MYSQL_ROOT_PASSWORD HERE !!!**

```
#!/bin/bash
docker build -t js_trainer_mysql .
docker run --name js_trainer_mysql -e MYSQL_ROOT_PASSWORD="V5k6hBk~5:<s7q" -d js_trainer_mysql
```

**!!! PLEASE CHANGE THE MYSQL_ROOT_PASSWORD HERE !!!**

It builds the docker container after the specified rules in the Dockerfile and deploys the container with the name:

* js_trainer_mysql

We set here an Environment Variable which will be used to initialize the Database later on.

## Docker Specifications

The Dockerfile used here is based on the [mysql/mysql-server](https://github.com/mysql/mysql-docker/tree/mysql-server/5.7) Dockerfile with some security and productivity based modifications:

* We dont't expose the Database Port anymore
* We prepare the Database for our Application with a new Database named phpbb
* We set a custom field in the phpbb database

### Dockerfile

```
FROM oraclelinux:latest
ENV PACKAGE_URL https://repo.mysql.com/yum/mysql-5.7-community/docker/x86_64/mysql-community-server-minimal-5.7.9-1.el7.x86_64.rpm

# Install server
RUN rpmkeys --import http://repo.mysql.com/RPM-GPG-KEY-mysql \
  && yum install -y $PACKAGE_URL \
  && yum install -y libpwquality \
  && rm -rf /var/cache/yum/*
RUN mkdir /docker-entrypoint-initdb.d

#Prepare Database
COPY docker-entrypoint.sh /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]

#Start Service
CMD ["mysqld"]

```
### Docker Entrypoint

In the docker-entrypoint.sh Script We initialize the Database as well as set a new root user and grant him all privileges on all tables. 

```
#!/bin/bash
set -e

# if command starts with an option, prepend mysqld
if [ "${1:0:1}" = '-' ]; then
	set -- mysqld "$@"
fi

if [ "$1" = 'mysqld' ]; then
	# Get config
	DATADIR="$("$@" --verbose --help --log-bin-index=/tmp/tmp.index 2>/dev/null | awk '$1 == "datadir" { print $2; exit }')"

	if [ ! -d "$DATADIR/mysql" ]; then
		if [ -z "$MYSQL_ROOT_PASSWORD" -a -z "$MYSQL_ALLOW_EMPTY_PASSWORD" -a -z "$MYSQL_RANDOM_ROOT_PASSWORD" ]; then
			echo >&2 'error: database is uninitialized and password option is not specified '
			echo >&2 '  You need to specify one of MYSQL_ROOT_PASSWORD, MYSQL_ALLOW_EMPTY_PASSWORD and MYSQL_RANDOM_ROOT_PASSWORD'
			exit 1
		fi
		mkdir -p "$DATADIR"
		chown -R mysql:mysql "$DATADIR"

		echo 'Initializing database'
		mysqld --initialize-insecure=on --user=mysql --datadir="$DATADIR"
		echo 'Database initialized'

		mysqld --user=mysql --datadir="$DATADIR" --skip-networking &
		pid="$!"

		mysql=( mysql --protocol=socket -uroot )

		for i in {30..0}; do
			if echo 'SELECT 1' | "${mysql[@]}" &> /dev/null; then
				break
			fi
			echo 'MySQL init process in progress...'
			sleep 1
		done
		if [ "$i" = 0 ]; then
			echo >&2 'MySQL init process failed.'
			exit 1
		fi

		mysql_tzinfo_to_sql /usr/share/zoneinfo | "${mysql[@]}" mysql
		
		if [ ! -z "$MYSQL_RANDOM_ROOT_PASSWORD" ]; then
			MYSQL_ROOT_PASSWORD="$(pwmake 128)"
			echo "GENERATED ROOT PASSWORD: $MYSQL_ROOT_PASSWORD"
		fi
		"${mysql[@]}" <<-EOSQL
			-- What's done in this file shouldn't be replicated
			--  or products like mysql-fabric won't work
			SET @@SESSION.SQL_LOG_BIN=0;
			DELETE FROM mysql.user where user != 'mysql.sys';
			CREATE USER 'root'@'%' IDENTIFIED BY '${MYSQL_ROOT_PASSWORD}' ;
			GRANT ALL ON *.* TO 'root'@'%' WITH GRANT OPTION ;
			DROP DATABASE IF EXISTS test ;
			FLUSH PRIVILEGES ;
			CREATE DATABASE phpbb;
		EOSQL
		if [ ! -z "$MYSQL_ROOT_PASSWORD" ]; then
			mysql+=( -p"${MYSQL_ROOT_PASSWORD}" )
		fi

		if [ "$MYSQL_DATABASE" ]; then
			echo "CREATE DATABASE IF NOT EXISTS \`$MYSQL_DATABASE\` ;" | "${mysql[@]}"
			mysql+=( "$MYSQL_DATABASE" )
		fi

		if [ "$MYSQL_USER" -a "$MYSQL_PASSWORD" ]; then
			echo "CREATE USER '"$MYSQL_USER"'@'%' IDENTIFIED BY '"$MYSQL_PASSWORD"' ;" | "${mysql[@]}"

			if [ "$MYSQL_DATABASE" ]; then
				echo "GRANT ALL ON \`"$MYSQL_DATABASE"\`.* TO '"$MYSQL_USER"'@'%' ;" | "${mysql[@]}"
			fi

			echo 'FLUSH PRIVILEGES ;' | "${mysql[@]}"
		fi
		echo
		for f in /docker-entrypoint-initdb.d/*; do
			case "$f" in
				*.sh)  echo "$0: running $f"; . "$f" ;;
				*.sql) echo "$0: running $f"; "${mysql[@]}" < "$f" && echo ;;
				*)     echo "$0: ignoring $f" ;;
			esac
			echo
		done

		if [ ! -z "$MYSQL_ONETIME_PASSWORD" ]; then
			"${mysql[@]}" <<-EOSQL
				ALTER USER 'root'@'%' PASSWORD EXPIRE;
			EOSQL
		fi
		if ! kill -s TERM "$pid" || ! wait "$pid"; then
			echo >&2 'MySQL init process failed.'
			exit 1
		fi

		echo
		echo 'MySQL init process done. Ready for start up.'
		echo
	fi

	chown -R mysql:mysql "$DATADIR"
fi

exec "$@"

```
In this configuration all entries in the Container are permanent. This will be used after the setup of the js_trainer_phpbb Container. 

## Modifications after js_trainer_phpbb

After the successfully installation of the [phpBB3 Forum](js_trainer_phpbb.md) we have to make a small adjustment in the Database to make the progress of our users work.
To do so we have to switch in the running Docker Container with the command:

* docker exec -ti js_trainer_mysql /bin/mysql -u root -p

Now enter your Password as set in the build_and_run.sh.
As we are now in a mysql shell please enter the following commands:

```
USE phpbb;

CREATE TABLE user_progress (
   tutorial_id int NOT NULL,   
   user_id mediumint(8) unsigned NOT NULL,      
   progress int DEFAULT 0,
   tutorial_finished boolean DEFAULT FALSE,
   PRIMARY KEY (tutorial_id, user_id),
   FOREIGN KEY (user_id) REFERENCES phpbb_users(user_id) 
   );
```

Now the full setup of this Container is completed.

