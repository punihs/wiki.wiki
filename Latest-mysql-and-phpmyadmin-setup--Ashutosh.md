# Source:- https://www.microhost.com/docs/tutorial/how-to-install-latest-mysql-5-7-on-centos-7/
 
# INSTALLATION OF MYSQL
               To download the latest version of MySQL, add the MySQL Yum repository to the repository list of your respective Linux distribution system.
```
wget https://dev.mysql.com/get/mysql57-community-release-el7-11.noarch.rpm
```
# You have downloaded the package with above command now for installation of those packages please use the following command:
```
sudo yum localinstall mysql57-community-release-el7-11.noarch.rpm
 ```
 
# for the installation of MySql server.
```
sudo yum install mysql-community-server -y 
```
the MySQL has been successfully installed. We will start the service of MySQL with the following command.
```
sudo systemctl start mysqld
```

# Before proceeding further, we will copy the temporary password with the following command.
```
grep 'temporary password' /var/log/mysqld.log
```
# Then;
```
sudo mysql_secure_installation
``` 




    
# Updating System Packages on CentOS
It is always recommended that you update the system to the latest packages before beginning any major installations. This is done with the command below:
```
sudo yum update
Installing Nginx
Install Nginx using the CentOS package manager yum as shown below:
sudo yum install nginx
 ```
# Checking Nginx Version
After installation, you can check the installed version of the Nginx web server on your CentOS 7 server by issuing the following command:
```
sudo nginx -v
```


# Install phpMyAdmin
Install phpMyAdmin using the CentOS package manager yum as shown below:
```
sudo yum -y install phpmyadmin
```` 
# Configure phpMyAdmin
After successfully installing phpMyAdmin, we are going to create a virtual host configuration as phpMyAdmin does not automatically create one itself.
Create a virtual host file named phpMyAdmin.conf in the /etc/nginx/conf.d.
sudo nano /etc/nginx/conf.d/phpMyAdmin.conf


# nginx conf file

server {
  listen  80;
  server_name staging-php.inditrunk.com;
 
  root   /usr/share/phpMyAdmin;
  index  index.php index.html;
 
  access_log /var/log/nginx/access.log;
  error_log /var/log/nginx/error.log;
 
  client_max_body_size 20M;
  location / {
    try_files $uri $uri/ /index.php?$args;
  }
 
  location ~ \.php$ {
    try_files $uri =404;
    include /etc/nginx/fastcgi_params;
    fastcgi_pass  127.0.0.1:9000;
    fastcgi_index   index.php;
    fastcgi_param PHP_VALUE "upload_max_filesize=128M \n post_max_size=128M";
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    fastcgi_buffer_size 16k;
    fastcgi_buffers 4 16k;
   }
}
 ```
sudo systemctl restart nginx
 ```
# Next is to restart the php-fpm, As shown as below:
 ```
sudo systemctl restart php-fpm
 ```
# Then after giving the domain name, we can be able to access phpmyadmin as follows:
```
sudo chmod 777 /var/lib/php/session/
```` 
 
 
 
 
 
# Step 1 – Install MySQL on Amazon Linux
```
sudo rpm -Uvh[ https://dev.mysql.com/get/mysql57-community-release-el7-11.noarch.rpm](https://dev.mysql.com/get/mysql57-community-release-el7-11.noarch.rpm)
 
rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2022
 ```
# After that run the following command to install the MySQL 5.7 packages on your systems. This will also install all other required dependencies.
```
sudo yum install mysql-community-server
```
# Once the MySQL installation is completed on your Amazon Linux system. You need to enable the MySQL service to start on system boot. Also, start the service using the following commands:
```
sudo systemctl enable mysqld 
sudo systemctl start mysqld
sudo grep 'temporary password' /var/log/mysqld.log 
 ```
2022-08-18T07:31:38.099501Z 1 [Note] A temporary password is generated for root@localhost: #######
 
# Step 2 – Post Installation Setup
The MySQL community server has been installed on your system. Now run the following command to apply security on the MySQL server. Simply execute the below command and follow the security wizard.
```
sudo mysql_secure_installation 
 ```
Enter the root password found in the above step, then set a new password for the MySQL root account. Next, follow the onscreen instructions and Press Y for all other operations to apply improved security.
Enter password for user root: [Enter current root password]
New password: [Enter a new root password]
Re-enter new password: [Re-Enter the new root password]
Estimated strength of the password: 100
 Change the password for root ? ((Press y|Y for Yes, any other key for No) : n
Remove anonymous users? (Press y|Y for Yes, any other key for No) : y
Disallow root login remotely? (Press y|Y for Yes, any other key for No) : y
Remove test database and access to it? (Press y|Y for Yes, any other key for No) : y
Reload privilege tables now? (Press y|Y for Yes, any other key for No) : y
All done!