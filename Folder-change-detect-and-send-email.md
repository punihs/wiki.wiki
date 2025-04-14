✅ 1. Install required tools
```
sudo apt install inotify-tools
```
```

#!/bin/bash

# === Configuration ===
WATCH_DIR="/var/www/html"               # Folder to monitor
EMAIL="your-email@example.com"          # Your email address
SUBJECT="Folder Change Detected"
LOG_FILE="/tmp/folder_changes.log"

# === Start Monitoring ===
inotifywait -m -r -e create -e modify -e delete "$WATCH_DIR" --format '%w%f %e' |
while read file event; do
    TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')
    MESSAGE="Change detected in $WATCH_DIR

File: $file
Event: $event
Time: $TIMESTAMP"

    echo "[$TIMESTAMP] $file - $event" >> "$LOG_FILE"

    echo "$MESSAGE" | mailx -s "$SUBJECT" "$EMAIL"
done
```

Run the following command to start watching folder
```
./folderchange_detect.sh
```