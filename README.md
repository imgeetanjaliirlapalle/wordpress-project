# WordPress Deployment.
 ## Introduction
 This project provides a comprehensive guide to deploying a WordPress website on a server using a web server
 (Apache) and a database (MariaDB). It walks through environment setup, installation of required
 dependencies, WordPress configuration, and final deployment steps to make the site publicly accessible.
 Following this guide ensures a secure, scalable, and production-ready WordPress deployment.
 ## Feature
 * Dynamic Website – WordPress provides a fully functional CMS for blogs, portfolios, or business
 websites.
 * Database-Driven – Uses MySQL/MariaDB to store content, user data, and settings.
 * Theme and Plugin Support – Easily customize the site with themes and plugins.
 * Scalable – Supports multiple users and high traffic when deployed on a proper server.
 # Prerequisites
 Before deploying the WordPress website, ensure the following are installed and configured:
 * Linux Server – Amazon Linux
 * Web Server – Apache installed and running.
 * PHP – Along with required PHP extensions.
 * Database – MariaDB for storing WordPress data.
 # Steps for Delpoyment
## Step 1: Launch EC2 instance and Establishing a secure connection to your EC2 instance
 1. Launch instance 

 ![tg](image/1.png)

 2. Copy the SSH command 

 ![tg](image/2.png)
3. Paste command in Git bash 

![tg](image/3.png)
## Step 2: Automating LAMP Stack Setup on AWS EC2
 1. Create a LAMP.sh file
 sudo vim LAMP.sh 
 ![tg](image/4.png)
2. Insert the code for installing apache, mysql and php
* sudo yum update 
* sudo yum install httpd mariadb105-server php -y 
* sudo systemctl start httpd mariadb php-fpm 
* sudo systemctl enable httpd mariadb php-fpm 

![tg](image/5.png)

3. Run the file 

![tg](image/6.png)
## Step 3: Download and Configure WordPress
 * Download WordPress 
* sudo wget https://wordpress.org/latest.tar.gz 
 * Extract the archive 
* sudo tar -xvzf latest.tar.gz 

![tg](image/7.png)
 ## Step 4: Remove latest.tar.gz
 sudo rm -rf latest.tar.gz 
ls 

![tg](image/9.png)
## Step 5: Go to the wordpress folder
 cd wordpress/ 

 ![tg](image/10.png)
## Step 6: Create WordPress Database
 1. Generate the username and password.
 * sudo mysql 
* alter user root@localhost identified by 'root'; 

![tg](image/11.png)
 2. Login to Mysql (mariadb105-server)
* sudo mysql -u root -p 

![tg](image/12.png)
3. Create Database
 # Create Database 
* create database wordpressdb; 
# Show Database 
* show databases; 

![tg](image/13.png)
 ## Step 7: Install Connector
 * sudo yum install php8.4-mysqlnd.x86_64 

 ![tg](image/14.png)
## Step 8: Change ownership of the files

![tg](image/15.png)
 ## Step 9: Paste the Public IP and Paste it in any browser.

 1. Click on Continue 
 ![tg](image/16.png)
2. Click on Let,s go 
![tg](image/17.png)
 3. Fill the information and click on Submit 
 ![tg](image/18.png)
4. Run the Installation 
![tg](image/19.png)
 5. Fill the information and click on Install Wordpress 
 ![tg](image/20.png)
6. Login to Wordpress 
![tg](image/21.png)
 7. Deployed Wordpress successfully
 ![tg](image/22.png) 
 8. Table automatically added to Database 
 ![tg](image/13.png)

