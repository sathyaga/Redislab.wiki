# Redislab Exercise: Step by step


1. First task was to install and configure Redis OSS on a Ubuntu instance running on AWS

Steps:
I) Login to Ubuntu instance using SSH/Putty, 
II) Run Updates:
* sudo apt update
* sudo apt-get install build-essential tcl
III) Download and Install Redis OSS
* cd /usr/local/src
* sudo wget http://download.redis.io/releases/redis-3.2.12.tar.gz
* sudo tar xzf redis-3.2.12.tar.gz
IV) sudo Make

