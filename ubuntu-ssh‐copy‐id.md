*** update sshd_config ***


```
cd .ssh
ssh-copy-id ubuntu@hostname
```


** PubkeyAuthentication and PasswordAuthentication to yes ***
```
sudo nano /etc/ssh/sshd_config

PubkeyAuthentication yes
PasswordAuthentication yes
```