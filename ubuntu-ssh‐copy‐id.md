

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