Welcome to the start of the collaboration efforts of making https://howtoadhd.com a central area for all ADHD brains to get the information they need to be successful with their lives.

## Requirements to pull:
* Git and setup: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
* Understanding of Git: https://try.github.io
* Docker: Use the stable version of the Community edition located here: https://docs.docker.com/engine/installation/#supported-platforms
* Composer https://getcomposer.org/doc/00-intro.md

## Building the wordpress site locally
1. Ensure docker is running ```docker status```
2. Ensure port 80 is open on your machine.
3. Clone the repo
4. ```make dev``` (it follows this: https://github.com/howtoadhd/howtoadhd.com/blob/master/Makefile) Be sure to also review the docker-compose.yml file for all the images you will be pulling.
5. You will be pulling a couple docker images from one of our lead developers, loreleiaurora for php-base and one for mainline-alpine
6. You machine will start building out all the images for making the website work. There are a few services that we have already built out so we don't have to worry about making additional services or building them later.
7. Notables: 
* fake-ses
* maria_db
* memcached
* phpmyadmin
* nginx
8. Run ```docker ps -a``` and ensure the output looks similar to this:

```CONTAINER ID        IMAGE                             COMMAND                  CREATED             STATUS              PORTS                                      NAMES```
```23fa46225411        howtoadhd/howtoadhd.com:nginx     "/start-container"       8 minutes ago       Up 8 minutes        0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp   howtoadhd_nginx_1
ea50620517d4        howtoadhd/howtoadhd.com:queue     "docker-php-entryp..."   8 minutes ago       Up 8 minutes                                                   howtoadhd_queue_1
378c31806080        hitwe/phpmemcachedadmin           "docker-php-entryp..."   8 minutes ago       Up 8 minutes        0.0.0.0:11212->80/tcp                      howtoadhd_phpmemcacheadmin_1
81cf534c3289        howtoadhd/howtoadhd.com:php-dev   "/start-container"       8 minutes ago       Up 8 minutes                                                   howtoadhd_php_1
74d185fff04d        phpmyadmin/phpmyadmin             "/run.sh phpmyadmin"     8 minutes ago       Up 8 minutes        0.0.0.0:3307->80/tcp                       howtoadhd_phpmyadmin_1
bdcd3b1537b7        memcached:latest                  "docker-entrypoint..."   8 minutes ago       Up 8 minutes        0.0.0.0:11211->11211/tcp                   howtoadhd_memcached_1
8a7a31becf88        mariadb:latest                    "docker-entrypoint..."   8 minutes ago       Up 8 minutes        0.0.0.0:3306->3306/tcp                     howtoadhd_db_1
1ac8bd08a036        howtoadhd_fake-ses                "node build/server..."   8 minutes ago       Up 8 minutes        0.0.0.0:4568->4568/tcp                     howtoadhd_fake-ses_1
6562e39d3ec8        lphoward/fake-s3                  "/usr/local/bin/fa..."   8 minutes ago       Up 8 minutes        0.0.0.0:4569->4569/tcp                     howtoadhd_fake-s3_1```

Once this is all built, you should see all the services completely built out and be able to access a blank Wordpress site that we hope to fill up with the important details to allow us to fulfill making our goal possible.