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
4. ```make dev``` (it follows this: https://github.com/howtoadhd/howtoadhd.com/blob/master/Makefile)
5. You will be pulling a couple docker images from one of our lead developers, loreleiaurora for php-base and one for mainline-alpine
6. You machine will start building out all the images for making the website work.
7. Notables: 
* fake-ses
* maria_db
* memcached
* phpmyadmin
* nginx