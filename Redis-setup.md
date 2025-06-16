***ubuntu***
```
sudo apt update
sudo apt install redis-server
sudo systemctl enable redis
sudo systemctl start redis
sudo systemctl status redis
```
***centos***
```
sudo yum install epel-release -y
sudo yum install redis -y
sudo systemctl start redis
sudo systemctl enable redis
sudo systemctl status redis
```