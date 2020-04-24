*** copy /usr/bin/minio to new server in same path(rsynch)***

```ssh
rsync -avh pulse@172.104.57.71:~/usr/bin/minio /usr/bin
```

*** copy .minio to new server in same path(rsynch)***
```ssh
rsync -avh pulse@172.104.57.71:~/.minio /home/pulse
```


*** copy minio in /home/pulse to new server in same path(rsynch)***
```ssh
rsync -avh pulse@172.104.57.71:~/minio /home/pulse
```


*** restart minio service***
```ssh
sudo systemctl status minio
sudo systemctl restart minio
sudo systemctl status minio
```


*** view .minio config for access key***
```ssh
nano .minio/config.json
```


