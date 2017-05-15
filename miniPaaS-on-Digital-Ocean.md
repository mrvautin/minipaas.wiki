Running `miniPaaS` on Digital Ocean is a relatively simple task. 

**Setting up the remote server on [Digital Ocean](https://m.do.co/c/d248e1e45937):**

1. Signup to Digital Ocean [here](https://m.do.co/c/d248e1e45937).
2. Create your new droplet using the `Create Droplet` button.
3. Select `Ubuntu` (for the sake of this guide). **Note: Don't forget to add your SSH keys.**
4. Copy your IP from [Digital Ocean](https://m.do.co/c/d248e1e45937) and SSH into your new server: `ssh root@ip_address`
5. Install Node if not installed with: `curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash - && apt-get install nodejs`
6. Install `unzip` if not already installed: `apt-get install unzip`
7. Install `pm2` with: `npm install pm2 -g`

**Setup on your local machine:**

1. Open your terminal and install `miniPaaS` with `npm install minipaas -g`
2. Enter the directory of your project and run `git init` if you haven't previously
3. Setup `miniPaaS` by running: `minipaas init` and follow the prompts

### Using miniPaaS

You need to simply add any changes using normal Git commands. 

1. To add all pending changes: `git add .`
2. Commit the changes with: `git commit -m 'my changes'`
3. Deploy them to the server with: `minipaas deploy`

Sometimes your local code and remote code can get out of sync. You can simply run a `minipaas rebuild` which will remove all remote files and redeploy the local code. **Note: This will also remove all data like uploads or local databases (SQLite etc) on your server.**

### Opening up your app to the outside world. 

Firstly you will want to install some kind of Webserver. We will be using Nginx.

Install Nginx with: `sudo apt-get install nginx`

Once setup you should be able to access your IP in the browser and get the Nginx welcome page. 

To setup Nginx to direct traffic to your Node app you will need to create an Nginx config:

`sudo nano /etc/nginx/sites-available/default`

A sample Nginx config is:

``` nginx
server {
    listen 80;
    server_name mydomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

**Note: You will need to change `3000` to the port your Nodejs app is running on and `mydomain.com` to whatever domain you want.**

You can then save the file and test Nginx using:

`sudo nginx -t`

If your test passes you can then reload the new Nginx config:

`sudo service nginx reload`

You should be able to access your website from your domain name. When you need to make any changes, see the `Using miniPaaS` section above.