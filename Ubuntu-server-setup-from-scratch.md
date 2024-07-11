setup IST
```
sudo rm /etc/localtime
sudo ln -s /usr/share/zoneinfo/Asia/Kolkata /etc/localtime
```

ADD host
```
sudo yum install git -y
git config --global user.name "$USER $(hostname)"
git config --global user.email "$USER@$(hostname)"
```

Generate SSH key if u like to clone any repo or to use ssh-copy-id
```
ssh-keygen -t rsa -b 4096 -C "$(git config --global user.email)"
```
 Add ssh public key to github([tech.shoppre@gmail.com](mailto:tech.shoppre@gmail.com)) https://github.com/settings/ssh/new
```
cat ~/.ssh/id_rsa.pub
```
 Ensure ssh-agent is enabled
```
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
```


22. install iptables

~~~
sudo yum -y install iptables-services
sudo systemctl start iptables
sudo systemctl enable iptables
```