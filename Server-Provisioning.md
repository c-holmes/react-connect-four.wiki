Install Node Source PPA & Nodejs
```
cd ~
curl -sL https://deb.nodesource.com/setup_6.x -o nodesource_setup.sh
sudo bash nodesource_setup.sh
sudo apt-get install nodejs
sudo apt-get install build-essential
```
Install PM2 - to manage and daemonize apps
```
sudo npm install -g pm2
```
Setup Nginx - used as a reverse proxy server
```
sudo apt-get update
sudo apt-get install nginx
sudo ufw allow 'Nginx HTTP'
```