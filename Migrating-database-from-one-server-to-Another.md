First we need to set this properties in old server (staging-mysql1.shoppre.com)

Edit and add below entries to file
   sudo nano ~/.my.cnf

[mysqldump]
host=staging-mysql1.shoppre.com
user=pulse
password='X*vf^35$R`ea-"c2'

[mysql]
host=staging-mysql1.shoppre.com
user=pulse
password='X*vf^35$R`ea-"c2'





migarting All databse at once

ssh pulse@staging-mysql1.shoppre.com "mysqldump --all-databases" | mysql -u pulse -p

migarting One database at once

ssh pulse@staging-mysql1.shoppre.com "mysqldump shoppre_campaign"  | mysql shoppre_campaign -u pulse -p