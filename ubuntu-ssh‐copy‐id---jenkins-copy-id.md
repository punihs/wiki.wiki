
From jenkins user to ubuntu user
```
sudo -u jenkins /bin/bash
cd to home
```
```
cd .ssh
ssh-copy-id ubuntu@hostname
```

***update sshd_config***

***PubkeyAuthentication and PasswordAuthentication to yes***
```
sudo nano /etc/ssh/sshd_config

PubkeyAuthentication yes
PasswordAuthentication yes
```