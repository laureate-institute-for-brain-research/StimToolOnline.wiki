# Installation Steps
Installation steps on Ubuntu 22 LTS. These installation steps were made in an attempt to find a balance between security and accessibility. These instructions assume you have a local admin user on the machine called "admin"

Main Steps are:
1. [Install Dependencies](#1-install-dependencies)
2. [User and Groups Setup](#2-user-group-setup)
2. [Clone repo](#3-clone-repo)
3. [Setup Mysql](#4-Setup-Mysql)
4. [Configure Nginx](#5-Setup-NGINX)
5. [Setup PM2](#6-Setup-PM2)

# 1. Install Dependencies
```
sudo apt install -y nginx mysql-server nodejs npm
```
# 2. Setup service account and groups
```
sudo useradd -d /opt/stimtool -m -r -s /bin/bash stimtool
sudo groupadd stimtool_admins && sudo groupadd pm2_admins
sudo usermod -aG stimtool_admins,pm2_admins admin
```

# 3. Clone Repo
```
#If not an admin of the LIBR organization, skip the first couple steps and use https to clone repo
#As the stimtool user, create a ssh key-pair
sudo su stimtool
ssh-keygen
#Add to the repo as a deploy key
git clone --config core.sharedRepository=true git@github.com:laureate-institute-for-brain-research/StimToolOnline.git 
```

# 4. Setup Mysql
mysql is used to store database.

`$ sudo systemctl start mysqld`

Grap the temporary password:

`$ sudo grep 'temporary password' /var/log/mysqld.log`

Run the secure installation:
 
`$ sudo mysql_secure_installation`

It will prompt you to change your root password. Setup a new password.
```
Output
The existing password for the user account root has expired. Please set a new password.

New password:
```

Once you have mysql setup, we must now setup a user account for stimtool.

Become the mysql root user using the command:

`$ mysql -u root -p`

Create the **stimtool** database.

`mysql> CREATE DATABASE stimtool;`

Generate a secure password, and use it in the example below instead of REPLACEME. Save this password to the password vault.

Create the database user weblogin for communication with the database. And give ALL PRIVILEGES.

`mysql> CREATE USER 'weblogin'@'localhost' IDENTIFIED BY 'REPLACEME';`

MySQL v8 default authentication plug was changed so need to be reverted back to work with sequelize.

`mysql> ALTER USER 'weblogin'@'localhost' IDENTIFIED WITH mysql_native_password BY 'REPLACEME';`

`mysql> flush privileges;`

Lastly for this user, all ALL privelges need to be granted to work with the database.

`mysql> GRANT ALL PRIVILEGES ON stimtool.* TO 'weblogin'@'localhost';`

Done. This mysql user is ready to work with the application.

Save these in a file called .env

Contents should look like
```
NODE_ENV=development
PORT=1185
MYSQL_HOST=localhost
MYSQL_USER=weblogin
MYSQL_PASSWORD=REPLACEME
MYSQL_DATABASE=stimtool
DATA_PATH=/media/data
TWILIO_ACCOUNT_SID=AXXXXXXXXXXXXXXXXXXXXXXXXXXXX
TWILIO_AUTH_TOKEN=AXXXXXXXXXXXXXXXXXXXXXXXXXXXX
MAILGUN_API_KEY=key-AXXXXXXXXXXXXXXXXXXXXXXXXXXXX
MAILGUN_DOMAIN=AXXXXXXXXXXXXXXXXXXXXXXXXXXXX
DASHBOARD_USER=brain
DASHBOARD_PASSWORD=######
```
Run *stimtool.js* for the first time for the application to create the necesary tables.

`$ node stimtool.js`

Once you see this message:
```
{"level":30,"time":1641342594803,"pid":6895,"hostname":"L00019188","msg":"Database Connected for Models"}

```
Exit the node process by pressint *Ctrl + C*


# 5. Configure NGINX

Make All Traffic Secure using nginx
Edit the configuration file:

`$ sudo vi /etc/nginx/nginx.conf`
Make sure it has these settings below
```
http {
    server_tokens off; # Prevents people from seeing node/express version
}

# HTTP — redirect all traffic to HTTPS
server {
    listen 80;
    listen [::]:80 default_server ipv6only=on;
    return 301 https://$host$request_uri;
}
```

### Create a secure diffie-helman group
Will make the app stay secure

`# sudo openssl dhparam -out /etc/nginx/dhparam.pem 4096`

### Create a configuration File for SSL
```
# Create snippits Folder
sudo mkdir /etc/nginx/snippits

# Create file
sudo touch /etc/nginx/snippets/ssl-params.conf

# Edit the File
sudo vi /etc/nginx/snippets/ssl-params.conf`
```
Paste Below. Replace **$DNS-IP-1** and **$DNS-IP-2** with your chosen resolver.

```
# See https://cipherli.st/ for details on this configuration
ssl_protocols TLSv1.2;# Requires nginx >= 1.13.0 else use TLSv1.2
ssl_prefer_server_ciphers on; 
ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-SHA384;
ssl_ecdh_curve secp384r1; # Requires nginx >= 1.1.0
ssl_session_timeout  10m;
ssl_session_cache shared:SSL:10m;
ssl_session_tickets off; # Requires nginx >= 1.5.9
ssl_stapling on; # Requires nginx >= 1.3.7
ssl_stapling_verify on; # Requires nginx => 1.3.7
resolver $DNS-IP-1 $DNS-IP-2 valid=300s;
resolver_timeout 5s; 
add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload";
add_header X-Frame-Options DENY;
add_header X-Content-Type-Options nosniff;
add_header X-XSS-Protection "1; mode=block";

# Add our strong Diffie-Hellman group
# Genereates from openssl dhparam -out /etc/nginx/dhparam.pem 4096
ssl_dhparam /etc/nginx/dhparam.pem;
```

### Configure Domain to use SSL
`sudo nano /etc/nginx/sites-enabled/default`
Paste Below, but replace the domain **app.example.com** with your domain
```
# HTTPS — proxy all requests to the Node app
server {
    # Enable HTTP/2
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name app.example.com;

    # Use certificates
    ssl_certificate /etc/nginx/snippets/wildcard_full_chain.crt;
    ssl_certificate_key /etc/nginx/snippets/wildcard_private.key;

    # Include the SSL configuration from cipherli.st
    include snippets/ssl-params.conf;

    location / {
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-NginX-Proxy true;
        proxy_pass http://localhost:1185/;
        proxy_ssl_session_reuse off;
        proxy_set_header Host $http_host;
        proxy_cache_bypass $http_upgrade;
        proxy_redirect off;
    }
}
```

### Place CERT and KEY and allow nginx to ready the files
Copy your wildcard_full_chain.crt to the **snippets** folder
Copy your wildecard_private.key to the *snippits** folder

Change the label (aka selinux context) of the file to something that nginx permitted to open:
```
$ chcon -t httpd_config_t /etc/nginx/snippets/wildcard_full_chain.crt 
$ chcon -t httpd_config_t /etc/nginx/snippets/wildcard_private.key
```
Test nginx configuration

```
$ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

### Allow SELinux Connection:
`sudo setsebool -P httpd_can_network_connect true`

### Start nginx
`sudo systemctl start nginx`

### Start nginx after restart
`sudo systemctl enable nginx.service`

# 6. Setup PM2
PM2 is a process manageement that handles all process relating to node tasks.
Like restartin the process during an error, and starting up the application during a restart.

Install pm2.

`sudo npm install -g`

Register this service to systemd to ensure that the application restarts when the machine restarts. 

`sudo pm2 startup systemd`

Run the command below to allow pm2 to startup after every reboot.

`pm2 startup`

Run the **stimtool.js** application 

`pm2 start stimtool.js`

Save the current process

`pm2 save`

Install pm2-logrotate module to save logs.
Default is to rotate every day @midnight

`pm2 install pm2-logrotate`

Logs are stored in **~/.pm2/logs**

It will prompt you to copy/paste the command. Do so and you should see it create a systemctl for the the pm2 service. This will not star the pm2 service along with the node.js app everytime the server restarts.


---

**At this point the application should now be up.**

Go to the IP address using a webbrowser.
example:

[http://172.16.10.3/](http://172.16.10.3/)

or where you setup your domain:

[https://tasks.laureateinstitute.org/](https://tasks.laureateinstitute.org/)