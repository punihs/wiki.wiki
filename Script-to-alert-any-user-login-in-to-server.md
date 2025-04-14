 Method: PAM with mailx — Send Email on User Login
🔧 Step 1: Edit PAM sshd config
```
sudo nano /etc/pam.d/sshd
```

🔧 Step 2: Create the alert script
```
sudo nano /usr/local/bin/login_alert.sh



#!/bin/bash

# Info
USER=$(whoami)
IP=$(echo $SSH_CONNECTION | awk '{print $1}')
HOSTNAME=$(hostname)
TIME=$(date)

# Email message
MESSAGE="User $PAM_USER just logged into $HOSTNAME from IP $IP on $TIME"
SUBJECT="Login Alert: $PAM_USER@$HOSTNAME"
EMAILS="your@email.com another@email.com"

echo "$MESSAGE" | mailx -s "$SUBJECT" $EMAILS
```

🔧 Step 3: Make the script executable

🔧 Step 4: Restart SSH
```
sudo chmod +x /usr/local/bin/login_alert.sh

sudo systemctl restart ssh
```