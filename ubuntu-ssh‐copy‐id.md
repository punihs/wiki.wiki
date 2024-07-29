*** update sshd_config ***


```
cd .ssh
ssh-copy-id ubuntu@hostname
sudo nano /etc/ssh/sshd_config
```

PubkeyAuthentication yes
PasswordAuthentication yes