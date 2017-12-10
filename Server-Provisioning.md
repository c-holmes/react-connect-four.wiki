### Setup Nginx - used as a reverse proxy server
```
sudo apt-get update
sudo apt-get install nginx
sudo ufw allow 'Nginx HTTP'
```
Setup nginx server block
```
nano /etc/nginx/sites-enabled/default 
```
```
server {
    listen 80;

    server_name connect4.cholmes.ca;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```
### Install Node Source PPA & Nodejs
```
cd ~
curl -sL https://deb.nodesource.com/setup_6.x -o nodesource_setup.sh
sudo bash nodesource_setup.sh
sudo apt-get install nodejs
sudo apt-get install build-essential
```
### Install PM2 - to manage and daemonize apps
```
sudo npm install -g pm2
```
### Rsync files to server
```
rsync -a react-connect-four/ root@IPADDRESS:/var/www/connect4
```
### Install Production Packages
```
npm install --production
```
### Install Mongodb
import GPG key from mongodb repo
```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927
```
Install MongoDB repo details
```
echo "deb http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list
sudo apt-get update
```
Install MongoDB Package itself
```
sudo apt-get install -y mongodb-org
```
Boot MongoDB
```
sudo systemctl start mongod
```
Check if the service has started properly & to enable automatically when sytem starts
```
sudo systemctl status mongod
sudo systemctl enable mongod
```
Open Mongo Shell & Create collection
```
mongo
use connectfour
db.createCollection("hostedGames", {})
```
Create a Admin User (Optional)
```
db.createUser({user: "AdminChris", pwd: "SecurePassword", roles: [ {role:"userAdminAnyDatabase", db:"admin" }]})
```
Enable Authorization (Optional)
```
nano /etc/mongod.conf
security:
  authorization: "enabled"
```