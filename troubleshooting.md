# Troubleshooting

<!-- toc -->

<br>

If you run in some nasty errors while deploying this Web-Application, feel free to contact us, but check out this page first.

## Reverse Proxy

### Error 503

If you visit your domain and get an error code 503 from the reverse proxy, wait a little bit and try again. The reverse proxy sometimes needs some time to collect all virtual hosts and to map them correctly.
If this does not solve your issue, try to visit the sub-domains of your entries and check for errors there. If they all work as required, check your default host and try again.

### Timeout

Maybe some firewall is blocking the docker socket or another application is already reserving the required ports. Check this with the command:

* docker ps -a | grep js_trainer_reverse_proxy

If the proxy has terminated with an error code, something went wrong. You can check the error message with

* docker logs js_trainer_reverse_proxy

## phpBB Installation

### Timeout

It has been reported on systems with a slow HDD, that there could be a problem with the default timeout of the reverse proxy and the creation of some config files or the database creation process. If you run into a connection timeout, run the js\_trainer\_phpbb container with the following run script:

**STOP THE REVERSE PROXY BEFORE**
```
docker run -p 80:80 -p 443:443 -v <[GIT ROOT/phpBB3]>:/var/www/html --name js_trainer_phpbb_test --link js_trainer_mysql:js_trainer_phpbb_test -e VIRTUAL_HOST=forum.test.org -d js_trainer_phpbb
```

After the installation procedure of phpBB you can delete this container and run the normal one with the reverse proxy. The files of your installation are kept in your file system.

### Error 500

If you find yourself in the case that you open the forum for installation and get an error 500 (Internal Server Error), go into your phpBB directory and delete the .htaccess file from there. Make sure to have root access there, because we change the rights of this folder to www-data (or http on some distributions).