nano /etc/mail.rc
```
set` smtp=smtps://email-smtp.us-west-2.amazonaws.com:465
set smtp-auth=login
set smtp-auth-user=<smtp-user>
set smtp-auth-password=<smtp-password>
set ssl-verify=ignore
set nss-config-dir=/etc/pki/nssdb/
```


https://www.digitalocean.com/community/tutorials/how-to-send-e-mail-alerts-on-a-centos-vps-for-system-monitoring