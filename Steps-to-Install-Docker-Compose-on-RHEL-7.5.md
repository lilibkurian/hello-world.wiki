Steps to Install Docker Compose on RHEL 7.5
install-compose To ensure you have the latest version, check the above install-compose link.

sudo curl -L "https://github.com/docker/compose/releases/download/1.22.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
sudo usermod -a -G docker-compose ec2-user
docker-compose --version