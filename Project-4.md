# Overview
Project 4 is the fourth project that I have completed as part of my SEC-440 class. It is the class' first look at doing some cloud based development, and involves setting up an https-only web application in the amazon cloud. This application must also have supported a SSO through another service using federated identity. 

# Setup
## Step 1: Creating my Amazon EC2 Instance
The first thing that I had to do was to create my amazon EC2 instance. I elected to follow the guide laid out by my professor in his video demonstration. This video can be viewed by clicking [here](https://drive.google.com/file/d/1Bo2ZSOJFln9OniaQCQtDSN3LD6HzEHPc/view?usp=sharing).

The steps were fairly basic. I logged into the AWS console through my provided education account. From there, I clicked on the ec2 service. Then, clicked launch a new instance, browsed the list until I found the free tier version of the Ubuntu 20.04 image, and created a new key as a part of launching the instance. I then adjusted the security rules to open both port 80 and port 443 to all traffic so that web users could connect to the instance once I had my webserver setup.

## Step 2: Initial Setup and creating the LAMP stack.
With access to my new instance, the first thing I had to do was run the commands `apt get update` and `apt get upgrade` to ensure that all the installed packages on the machine would be up to date. Once the updates finished installing, I moved on to the next step, which was to get my LAMP stack installed and functioning.

I largely followed [this](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-20-04) guide, which explained how to create a functioning LAMP stack on Ubuntu 20.04. The only deviations I made from the given instructions were as follows.

1. I did not enable the MySQL Validate Password Plugin.
2. I did not create an initial virtual host for my website (skipped step 4).
3. I did not test php processing on my webserver (skipped step 5).
4. I did not test database connection from PHP (skipped step 6).

After following the other steps, I had a functioning LAMP stack that was ready for use.

## Step 3: Updating Apache2 config to be HTTPS only

With these steps completed, the next thing that I had to do was to update my configuration of Apache2 to be HTTPS only. This was a fairly simple process. Firstly, I had to enable the already installed mod_ssl command using the command `sudo a2enmod ssl`. After this, I restarted apache using the command `sudo systemctl restart apache2`

I then created my openssl certificate and private key using the command `sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt`. These were the key and certificate files that I would be using to enable ssl on my machine.

When prompted, I filled in all the information, using my name as the server's common name, and my school email address as the email address on the cert.

I then had to reconfigure apache to use this cert. This required me to create a new configuration file in the /etc/apache2/sites-available/ folder, which can be viewed in my codebase on this repo [here](https://github.com/farrowking37/SEC-440/blob/main/Project_4/ec2apache2.conf). This file specifies the creation of a new virtual host using a new webroot folder to use the key and cert I created in order to encrypt web traffic. It also specifies that any HTTP traffic addressed to my device should automatically be redirected to use HTTPS. After the creation of this file, I again restarted my device.

## Step 4: Installing WordPress
As usual, the installation of WordPress on my existing LAMP stack was fairly painless. First, I had to create a database for wordpress to use by inputting the following commands.
1. `CREATE DATABASE wordpress DEFAULT CHARACTER SET utf9 COLLATE utf8_unicode_ci;`
2. `CREATE USER 'wordpressuser'@'%' IDENTIFIED WITH mysql_native_password BY 'my_password';`
3. `GRANT ALL ON wordpress.* to 'wordpressuser'@'%';`
4. `FLUSH PRIVILEGES;`

With the SQL database setup, I installed some recommended php extensions that are often used with wordpress with the following command.
`sudo apt install php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip`

With these plugins installed I again restarted the webserver with the command `sudo systemctl restart apache2`.

I then moved into the /tmp directory, and downloaded and installed wordpress using the following commands.
1. `curl -O https://wordpress.org/latest.tar.gz`
2. `tar xzvf latest.tar.gz`
3. `cp /tmp/wordpress/wp-config/sample.php /tmp/wordpress/wp-config.php`
4. `mkdir /tmp/wordpress/wp-content/upgrade`
5. `sudo cp -a /tmp/wordpress/. /var/www/john/`
6. `sudo chown -R www-data:www-data /var/www/john`
7. `sudo find /var/www/john/ -type d -exec chmod 750 {} \;`
8. `sudo find /var/www/john/ -type f -exec chmod 640 {} \'`
9. `sudo vi /var/www/john/wp-config`

Within the wp-config file, I updated the database information to match the database that I had created previously for WordPress.

I then completed the installation through the web interface, creating a user named john and saving off the default generated password. I set my school email to be the email for the site, and discouraged search engine indexing.

This completed my installation of WordPress, and I was dropped into the admin console.

## Step 5: Enabling Discord SSO.
The final step in this process was to enable discord SSO capability. I did this by installing the miniorange SSO plugin, and configuring it.

I used [this](https://plugins.miniorange.com/guide-to-configure-discord-as-oauth-server) guide produced by miniorange to complete the process, skipping steps 1.1, 1.2, and 4 as these were optional.

Under step 3, user attribute mapping, I mapped the username to the username field in WordPress.

With these steps completed I now had functioning SSO for my wordpress site.

# Discussion
Overall, this lab was one of the easier labs that I have completed as part of this class. Part of it was due to the ease of use of the new portions. Amazon AWS is configured to provide easy to use and access virtual machines for general computing use. WordPress has extensive plugin options that were more than capable of providing easy inbuilt SSO. I also hit only one significant snag in this process. I originally attempted to use Google's SSO option for my page, but unfortunately it was incompatible with my default wordpress configuration. This is because google authentication does not allow for bare ip address in it's redirect URLs, something wordpress was configured to do by default. I could not find how to change this setting, so I instead tried another approach. 

Overall I'm very happy with the results!

