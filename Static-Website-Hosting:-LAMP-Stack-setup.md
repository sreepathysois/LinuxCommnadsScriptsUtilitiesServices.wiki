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


   



