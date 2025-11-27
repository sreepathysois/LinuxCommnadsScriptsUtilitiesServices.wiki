# LAMP Stack set-up and Hosting Websites

This page is to provide steps to setup LAMP stack and host a static/dynamic websites. 

## Install Dependencies and requirements  

* sudo apt-get install apache2 libapache2-mod-php php php-mysql -y

## Download or clone source code of websites 

* Download a Website from https://html5up.net/  

* Download a Website from https://freehtml5.co/   

  
## Configure Webserver to serve your website 

* sudo unzip Downloads/html5up-*.zip  -d mysite

* sudo cp -rf mysite /var/www/html/.     

### Edit and Configure apache2 configs 

* Edit file /etc/apache2/sites-available/000-default.conf 

 DocumentRoot /var/www/html/mysite 

* sudo systemctl restart apache2

## Access the site 

* Go to Browse   --->  http://IpAddressOfServer or http://localhost





# LAMP Stack Setup and Website Hosting – Command Reference

This markdown provides important commands used to install and configure LAMP stack and host static/dynamic websites on Ubuntu.

---

## Install LAMP Components

| Command | Description |
|--------|-------------|
| `sudo apt-get update` | Updates package list. |
| `sudo apt-get install apache2 -y` | Installs Apache Web Server. |
| `sudo apt-get install libapache2-mod-php php php-mysql -y` | Installs PHP and required modules. |
| `systemctl status apache2` | Checks if Apache is running. |
| `systemctl restart apache2` | Restarts Apache service. |

---

## Download/Clone Website Source Code

| Command | Description |
|--------|-------------|
| `cd ~/Downloads` | Move to Downloads directory. |
| `wget https://example.com/site.zip` | Download a website template (example). |
| `sudo unzip html5up-*.zip -d mysite` | Extract downloaded template to folder `mysite`. |

Website templates can be downloaded from:

- https://html5up.net/
- https://freehtml5.co/

---

## Deploy Website to Apache Web Root

| Command | Description |
|--------|-------------|
| `sudo cp -rf mysite /var/www/html/` | Copy website files to Apache web directory. |
| `ls /var/www/html/` | Verify copied files. |
| `sudo chown -R www-data:www-data /var/www/html/mysite` | Set correct ownership for Apache. |

Apache web root directory:

/var/www/html/

yaml
Copy code

---

## Configure Apache DocumentRoot

| Command | Description |
|--------|-------------|
| `sudo nano /etc/apache2/sites-available/000-default.conf` | Open default site config. |

Update this line inside the config:

DocumentRoot /var/www/html/mysite



Apply changes:

| Command | Description |
|--------|-------------|
| `sudo systemctl restart apache2` | Reload Apache with new configuration. |

---

## Access the Hosted Website

| URL | Purpose |
|-----|---------|
| `http://<Server-IP>` | Access site remotely using the server's IP address. |
| `http://localhost` | Access site locally from the same server. |

---

## Important Directories

| Path | Description |
|------|-------------|
| `/var/www/html/` | Default web hosting directory for Apache. |
| `/etc/apache2/` | Apache configuration directory. |
| `/etc/apache2/sites-available/` | Directory for virtual host configuration files. |
| `/var/log/apache2/` | Location of Apache access and error logs. |

---

## Useful Apache Commands

| Command | Description |
|--------|-------------|
| `systemctl status apache2` | Check Apache runtime status. |
| `systemctl restart apache2` | Restart Apache service. |
| `sudo tail -f /var/log/apache2/access.log` | View real-time website access logs. |
| `sudo tail -f /var/log/apache2/error.log` | View real-time error logs for troubleshooting. |

---

