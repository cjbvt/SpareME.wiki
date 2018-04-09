```
# install packages
sudo yum update -y
sudo yum install -y git docker python3
sudo pip3 install --upgrade pip3
pip install --user docker-compose

# start docker service
sudo systemctl enable docker.service
sudo systemctl start docker.service

# add user to docker group
sudo groupadd docker
sudo gpasswd -a $USER docker
exec sudo su -l $USER

# get api code
git clone https://github.com/cjbvt/SpareME.git
cd Spareme/api/

# Write super secret environment variables into
# config file.
vi env_file

# Write super secret firebase key to config file.
vi flask/firebase-private-key.json

# Start database container.
docker-compose up --build -d db

# Start web server container.
docker-compose up --build -d nginx

# Use `docker ps` and wait until nginx container
# is healthy before starting the letsencrypt
# container. The Let's Encrypt service contacts
# the web server as part of the
# challenge-response process so it must be running

# Start SSL cert container.
docker-compose up --build -d letsencrypt
```
