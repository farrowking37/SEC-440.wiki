# Overview
Project 3 is the third project that I have completed as a part of my SEC-440 class. It expands upon some of the work that I have done in Project 2, which made my web services redundant. Now with redundant web services established, this project seeks to run a more full featured web application on those devices. This application has a web front-end and an SQL back end, and both are redundant.

# Device Info
* web01 - Primary Web Server, running CentOS 7
* web02 - Secondary Web Server, running CentOS 7
* u1 - Primary SQL Database Server, running Ubuntu 18
* u2 - Secondary SQL Database Server, running Ubuntu 18
* xubuntu-lan - Workstation used to configure WordPress on web01 and web02, running Xubuntu

# Setup
## Step 1: Basic Configuration for u1 and u2
The first step in this project was creating a sudo enabled user for the work. I named my user john. This can be accomplished with the commands `adduser john` and `usermod -aG sudo john`. As this is a Ubuntu device, the password will be created as part of the `adduser` command automatically. I repeated this process on both devices.

Then, the next step was performing the basic setup to get both u1 and u2 online and connected to the internet. Since these are both Ubuntu devices, this means editing the netplan configuration file. You can find this file in /etc/netplan, it's exact name will depend on the interface you have in your machine. Both the netplan files for u1 and u2 can be viewed in the github repo for this project. Once configured correctly, the service needs to be restarted with the command `sudo netplan apply`


Finally, both machines had to have their hostnames updated. On each machine, I used the command `sudo hostnamectl set-hostname [desiredhostname]`.
I also ran `apt-get update` and `apt-get upgrade` to ensure that the services and programs installed by default were up to date on the images.

## Step 2: Configuring keepalived for virtual IP addressing
The next step on each device was to install the keepalived utility to allow for a virtual IP address to be shared between u1 and u2 using VRRP. This would allow me to treat the two devices as a redundant cluster later once I had SQL installed and was moving on to installing wordpress. To install the service, the command `sudo apt install keepalived` was used. I then enabled the service with the command `sudo systemctl enable keepalived` to ensure that the service would start on reboot. 

With these steps completed, I had to create a configuration file for the service on each device. The file `/etc/keepalived/keepalived.conf` needs to be created on each device. These configuration files can be found in the github project folder for Project 3. They establish u1 as the master and u2 as the backup, and sets their priority to match.

Finally, to ensure that I could later set services to bind to both the virtual IP address as well as the actual assigned IP, I altered a setting in `/etc/sysctl.conf`, uncommenting the line `net.ipv4.ip_nonlocal_bind = 1` on each device. I then restarted both computers to make sure that any settings took hold.

## Step 3: Configuring Redundant MariaDB on u1 and u2
With all other steps to complete, the last step that needed to be completed on these devices was to install and configure MariaDB as the database I would be using on the back-end of my WordPress cluster. This was accomplished first by editing the config file `/etc/mysql/my.cnf` on each device. A copy of the current running config file for these devices can be found in my github project folder for Project 3. This config file establishes the parameters regarding replication, and tells the server to bind to all addresses for remote connection. After I made these alterations I reloaded the service with the command `systemctl restart mysql` to make sure the changes applied.

From there, I followed [this guide](https://snapshooter.io/blog/how-to-setup-mysql-master-slave-replication-on-ubuntu-1804) written by Hitseh Jethva on snapshooter.io on how to set up MYSQL Master Slave Replication on Ubuntu 18.04. This guide shows how to establish a one-way replication relationship between two MariaDB instances. I followed this guide once to connect u1 to u2, and then again to replicate u2 back to u1. Now, when either database updates the slave process running on the other server notes the update and updates their own table accordingly. This results in there being two users named "replica" in the database, one associated with each of the two SQL servers.

## Step 4: Preparing Redundant MariaDB cluster for WordPress installation.
With the database setup and properly replicating, the next and final configuration step that I took on the database was to prepare it for WordPress installation. This typically involves the creation of a single user and a WordPress database, and then granting privileges on the database to the user. However, as there will be two different servers connecting to the cluster, and they will be doing so remotely, two WordPress users need to be created. To setup the database, I entered the following commands into u1.
`CREATE DATABASE wordpress;`

`CREATE USER wordpressuser@[web01's ip] IDENTIFIED BY 'password';`

`CREATE USER WORDPRESSUSER@[web02's ip] IDENTIFIED BY 'password';`

`CREATE ROLE wordpressrole;`

`GRANT ALL PRIVILEGES ON wordpress.* TO wordpressrole;`

`GRANT wordpressrole TO wordpressuser@[web01's ip];`

`GRANT wordpressrole TO wordpressuser@[web02's ip];`

These commands create the WordPress database, create one WordPress user that each web server can user, and establishes a role that grants all privileges to the WordPress database. I then give this role to both WordPress users, and they are both able to modify the table. With that completed, the database cluster was prepared for the WordPress installation.

## Step 5: Installing WordPress on web01 and web02
This was the final step in the process, but one that had a few small complications. Typically, all that would need to be done is to install php and the relevant packages, then download the latest version of WordPress and complete installation. In this instance, a few changes had to be made to these devices before this could be completed. All these commands were run on both devices.

First, I had to install PHP version 5.6 or later. The most up to date PHP package available in CentOS 7 by default is PHP version 5.4. To rectify this issue, I followed [this guide](https://www.tecmint.com/install-php-5-6-on-centos-7/) that walked through the steps of adding the extra repos, selecting PHP version 5.6, and then installing PHP. Once I had completed that process, the command `sudo yum install php php-mysql php-gd` completed the process. Once this was completed I restarted Apache with the command `sudo systemctl restart httpd` so that it would restart with PHP functionality.

Secondly, I had to install wordpress. This can be done using the following commands

`wget http://wordpress.org/latest.tar.gz`

`tar xzvf latest.tar.gz`

`sudo rsync -avP ~/wordpress /var/www/html`

`sudo rm /var/www/html/index.html`

`sudo chown -R apache:apache /var/www/html/*`

This downloads the most recent version of Apache, moves all of the Apache files to their correct place in the web root folder, and then ensures that the Apache user has permissions for that folder. I also have to remove the existing index.html file so that the WordPress installation could be completed.

Before I could move on to the WordPress installation page, I had to update an SELinux policy to allowed httpd to make database connections. Failure to do this will result in being unable to connect to the database. This can be fixed simply by running the command `sudo setsebool -P httpd_can_network_connect_db on`. With that complete, I browsed to the IP address of web01 and web02 in turn from xubuntu lan, and followed the simple WordPress installation process.

WordPress was unable to automatically save the generated configuration files, so each time one was made I saved it to a file on xubuntu-lan, and used SCP to copy it from the workstation to the relevant webserver. This file was placed into the `/var/www/html/` folder, and the config for both servers can be viewed in the project folder in github for Project 3. The first time this process completed, I clicked the install button at the end of the process, was notified WordPress had been installed, and created a user and password for the blog. The second time this was completed I was notified that WordPress was already installed. This is as desired, as both servers are running the same WordPress site.

With that step completed, the project is complete! No other alterations had to be made to the load balancers or web servers. 

# Discussion
This was one of the hardest labs that I've had to complete as part of any class so far. Part of that was that I started the project late, and did not effectively utilize the time given to complete it. Another part, was in the difficulty of accomplishing some of these steps. Getting the MariaDB replication to work as intended required me to try multiple source's guides. Eventually, I found one that worked, and was able to get a mostly stable system. I also spent a significant amount of time troubleshooting the wordpress installation step, as no guide suggests to check your SELinux issues if you are having problems connecting to your SQL database. 

Overall, I am proud of the results! Though I did not utilize all of the available devices for my database, it is still redundant and effective. 
