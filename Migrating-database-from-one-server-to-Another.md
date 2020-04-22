First we need to set this properties in old server (staging-mysql1.shoppre.com)

**Edit and add below entries to file**
  ```sh 
sudo nano ~/.my.cnf


[mysqldump]
host=staging-mysql1.shoppre.com
user=pulse
password='password'

[mysql]
host=staging-mysql1.shoppre.com
user=pulse
password='password'

~~~



**migarting All databse at once**
  ```sh
ssh pulse@staging-mysql1.shoppre.com "mysqldump --all-databases" | mysql -u pulse -p
~~~

**migarting One database at once**
  ```sh
~~~
ssh pulse@staging-mysql1.shoppre.com "mysqldump shoppre_campaign"  | mysql shoppre_campaign -u pulse -p