https://docs.aws.amazon.com/ebs/latest/userguide/recognize-expanded-volume-linux.html

```
sudo lsblk
sudo growpart /dev/xvda 1
sudo lsblk
df -hT
sudo resize2fs /dev/xvda1
```