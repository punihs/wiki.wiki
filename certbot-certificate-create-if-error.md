**Add the following location block (if it does not already exist)**
```
server {
    listen 80;
    server_name subdomain.example.com;

    location /.well-known/acme-challenge/ {
        root /usr/share/nginx/html;
    }

    # Other configurations...
}

```

**Create a Test File**
```
sudo mkdir -p /usr/share/nginx/html/.well-known/acme-challenge
echo "test" | sudo tee /usr/share/nginx/html/.well-known/acme-challenge/test.txt

```

**Verify that the file is accessible by visiting and You should see the word "test" if everything is set up correctly.**

```
sudo nginx -t
sudo systemctl reload nginx
curl http://subdomain.example.com/.well-known/acme-challenge/test.txt
sudo nginx -t
sudo systemctl reload nginx

```

**Re-run Certbot**

```
sudo certbot certonly --webroot -w /usr/share/nginx/html -d subdomain.example.com

```

***Now certificate is created and restore the old configuration***
```
sudo nano subdomain.example.com
```