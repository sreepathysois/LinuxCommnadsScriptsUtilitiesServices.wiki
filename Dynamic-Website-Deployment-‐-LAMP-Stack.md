# Cafe Dynamic Website – Step-by-Step Deployment Guide (Ubuntu)

---

## Step 1: Clone the Repository

```bash
git clone https://github.com/sreepathysois/Cafe_Dynamic_Website.git  
```
## Step 2: Update System Packages 
```bash
sudo apt update
```
## Step 3: Install Required Packages
```bash
sudo apt install apache2 libapache2-mod-php php mysql-server mysql-client php-mysql -y
```
## Step 4: Copy Project Files to Apache Web Root
```bash
sudo cp -r Cafe_Dynamic_Website/mompocafe /var/www/html/cafedynamic 
```

## Step 5: Set Proper Ownership and Permissions
```bash
sudo chown -R www-data:www-data /var/www/html/cafedynamic
sudo chmod -R 755 /var/www/html/cafedynamic
```

## Step 6: Start and Enable Services
```bash
sudo systemctl enable apache2
sudo systemctl start apache2

sudo systemctl enable mysql
sudo systemctl start mysql  

```

## Step 7: Login to MySQL as Root
```bash
sudo mysql -u root -p
```

## Step 8: Create Database and User
```bash
CREATE USER 'bda'@'localhost' IDENTIFIED BY 'msis@123';
CREATE DATABASE cafedb;
GRANT ALL PRIVILEGES ON cafedb.* TO 'bda'@'localhost';
FLUSH PRIVILEGES;
EXIT;

```

## Step 9: Import Database Schema
```bash
mysql -u bda -p 

use cafedb; 

source Cafe_Dynamic_Website/mompopdb/create-db.sql; 
```


## Step 10: Create Apache VirtualHost Configuration 
```bash
sudo nano /etc/apache2/sites-available/cafedynamic.conf

<VirtualHost *:80>
    ServerName cafedynamic.local
    DocumentRoot /var/www/html/cafedynamic

    <Directory /var/www/html/cafedynamic>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/cafedynamic_error.log
    CustomLog ${APACHE_LOG_DIR}/cafedynamic_access.log combined
</VirtualHost>
```
## Step 11: Enable the VirtualHost and Required Modules 
```bash
sudo a2ensite cafedynamic.conf
sudo a2enmod rewrite
```
## Step 12: Restart Apache Service 
```bash
sudo systemctl restart apache2
```

## Step 13: (Optional) Configure Local DNS Entry 

```bash
sudo nano /etc/hosts

127.0.0.1   cafedynamic.local 

```

## Step 14: Verify Application Deployment 

```bash

Open a browser and access:

http://cafedynamic.local


or

http://<SERVER_IP>  

```