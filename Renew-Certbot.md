```ssh
sudo crontab -e



0 0 */10 * * certbot renew >> /logs/certbot-cron.log 2>&1
```