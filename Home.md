# Redislab Exercise: Step by step


## I. First task was to install and configure Redis OSS on a Ubuntu instance running on AWS

1. Login to Ubuntu instance using SSH/Putty
2. Run Updates:
* sudo apt update
* sudo apt-get install build-essential tcl
3. Download and Install Redis OSS
* cd /usr/local/src
* sudo wget http://download.redis.io/releases/redis-3.2.12.tar.gz
* sudo tar xzf redis-3.2.12.tar.gz
4. sudo Make

