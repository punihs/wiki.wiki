
Add configuration in both servers

1. current live server
**Edit and add below entries to file**
  ```sh 
sudo nano ~/.my.cnf


[mysqldump]
host=current live server
user=root
password='password'
 ```


2. Add configuration in new server

  ```sh 
sudo nano ~/.my.cnf

[mysql]
host=staging-mysql1.shoppre.com
user=root
password='password'
 ```

**migarting All databse at once**
  ```sh
ssh pulse@hostname "mysqldump --all-databases" | mysql -u pulse -p
 ```

**migarting One database at once**
  ```sh
ssh pulse@hostname "mysqldump shoppre_campaign"  | mysql shoppre_campaign -u pulse -p
 ```