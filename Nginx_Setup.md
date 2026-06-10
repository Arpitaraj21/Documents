# Nginx Local Domain Setup with SSL on Ubuntu

> Serving a static website via a custom local domain (`tissue-culture.local`) with HTTPS using a self-signed SSL certificate on Ubuntu.

---

## Table of Contents

1. [Overview](#overview)
2. [Step 1 — Navigate to the Web Root](#step-1--navigate-to-the-web-root)
3. [Step 2 — Create the Project Folder](#step-2--create-the-project-folder)
4. [Step 3 — Copy Static Files into the Web Root](#step-3--copy-static-files-into-the-web-root)
5. [Step 4 — Reorganise Files (Flatten the Folder)](#step-4--reorganise-files-flatten-the-folder)
6. [Step 5 — Configure Nginx Virtual Host](#step-5--configure-nginx-virtual-host)
7. [Step 6 — Add Domain to /etc/hosts](#step-6--add-domain-to-etchosts)
8. [Step 7 — Enable the Site](#step-7--enable-the-site)
9. [Step 8 — Test Nginx Configuration](#step-8--test-nginx-configuration)
10. [Step 9 — Reload Nginx](#step-9--reload-nginx)
11. [Step 10 — Add SSL Certificate](#step-10--add-ssl-certificate)
12. [Result](#result)
13. [Troubleshooting](#troubleshooting)

---

## Overview

This document explains every terminal command used to host the **Tissue Culture** static website on a local Nginx server and access it via the custom domain `tissue-culture.local` with HTTPS.

> **What is Nginx?**
> Nginx (pronounced *engine-x*) is a high-performance web server. On Ubuntu it listens for HTTP requests on port 80 and serves files from a directory you configure.

---

## Step 1 — Navigate to the Web Root

```bash
cd /var/www
```


|
 Part 
|
 Meaning 
|
|
------
|
---------
|
|
`cd`
|
**
Change Directory
**
 — moves your shell prompt into the given folder 
|
|
`/var/www`
|
 The conventional Ubuntu directory where web content lives. Nginx's default site already serves from 
`/var/www/html`
|

After this command your prompt shows:
```
arpita@arpita-Latitude-5420:/var/www$
```

---

## Step 2 — Create the Project Folder

```bash
sudo mkdir tissue-culture
```


|
 Part 
|
 Meaning 
|
|
------
|
---------
|
|
`sudo`
|
**
Super-user do
**
 — temporarily runs the next command as root (administrator). Required because 
`/var/www`
 is owned by root 
|
|
`mkdir`
|
**
Make Directory
**
 — creates a new empty folder 
|
|
`tissue-culture`
|
 The name of the new folder. Must match the 
`root`
 path you set in Nginx later 
|

> **Why `sudo`?**
> `/var/www` is owned by root so normal users cannot create files there. `sudo` elevates your permission for just that one command. You are asked to enter your password to confirm.

---

## Step 3 — Copy Static Files into the Web Root

```bash
sudo cp -r ~/Downloads/Tissue\ Culture/ /var/www/tissue-culture
```


|
 Part 
|
 Meaning 
|
|
------
|
---------
|
|
`sudo`
|
 Elevated privileges — 
`/var/www`
 requires root 
|
|
`cp`
|
**
Copy
**
 — copies files or directories from one location to another 
|
|
`-r`
|
**
Recursive
**
 flag — copies the entire directory tree including all sub-folders and files inside it 
|
|
`~/Downloads/Tissue\ Culture/`
|
 Source path. 
`~`
 is a shortcut for your home directory (
`/home/arpita`
). The backslash (
`\`
) escapes the space in the folder name so the shell treats it as one argument 
|
|
`/var/www/tissue-culture`
|
 Destination — the folder you just created 
|

**Resulting structure after copy:**
```
/var/www/tissue-culture/
  └── Tissue Culture/
        ├── index.html
        ├── style.css
        └── assets/
```

---

## Step 4 — Reorganise Files (Flatten the Folder)

Because `cp` created a nested folder, move the files one level up so Nginx can find `index.html` directly under `/var/www/tissue-culture`.

```bash
sudo mv Tissue\ Culture/assets/ .
sudo mv Tissue\ Culture/index.html .
sudo mv Tissue\ Culture/style.css .
```


|
 Part 
|
 Meaning 
|
|
------
|
---------
|
|
`sudo`
|
 Root privileges needed to write inside 
`/var/www/tissue-culture`
|
|
`mv`
|
**
Move
**
 — moves (or renames) a file or folder. Unlike 
`cp`
, the original location is empty after the move 
|
|
`Tissue\ Culture/assets/`
|
 Source path — the 
`assets`
 sub-folder inside the nested directory 
|
|
`.`
|
 Destination — a single dot means 
**
the current working directory
**
 (
`/var/www/tissue-culture`
) 
|

After all three moves, `ls` confirms the flat layout:
```
assets/   index.html   style.css   'Tissue Culture'/
```

> **Clean up** the now-empty nested folder:
> ```bash
> sudo rm -r 'Tissue Culture'/
> ```

---

## Step 5 — Configure Nginx Virtual Host

```bash
sudo nano /etc/nginx/sites-available/tissue-culture
```


|
 Part 
|
 Meaning 
|
|
------
|
---------
|
|
`sudo`
|
 Writing inside 
`/etc/`
 requires root permission 
|
|
`nano`
|
 A simple terminal text editor — opens the file for editing directly in the terminal 
|
|
`/etc/nginx/sites-available/`
|
 Nginx stores one config file per site here. The file is 
**
inactive
**
 until it is linked into 
`sites-enabled/`
|
|
`tissue-culture`
|
 The config filename — matching the domain is a convention 
|

**Paste this config, then save with `Ctrl+O` → `Enter` → `Ctrl+X`:**

```nginx
server {
    listen 80;
    server_name tissue-culture.local;

    root /var/www/tissue-culture;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

**Config directives explained:**


|
 Directive 
|
 Meaning 
|
|
-----------
|
---------
|
|
`listen 80`
|
 Nginx listens for incoming HTTP traffic on port 80 (standard HTTP port) 
|
|
`server_name tissue-culture.local`
|
 The domain name this block responds to. Nginx matches this against the HTTP 
`Host`
 header sent by the browser 
|
|
`root /var/www/tissue-culture`
|
 The folder on disk that Nginx treats as the website root 
|
|
`index index.html`
|
 The file Nginx serves when a directory is requested 
|
|
`location /`
|
 A block that matches 
**
all
**
 URL paths 
|
|
`try_files $uri $uri/ =404`
|
 Try to serve the exact file, then as a directory, return 404 if neither exists 
|

---

## Step 6 — Add Domain to /etc/hosts

```bash
sudo nano /etc/hosts
```

Add this line at the **bottom** of the file:

```
127.0.0.1   tissue-culture.local
```


|
 Part 
|
 Meaning 
|
|
------
|
---------
|
|
`127.0.0.1`
|
 The 
**
loopback IP
**
 — always points back to your own machine (localhost) 
|
|
`tissue-culture.local`
|
 The custom domain. 
`.local`
 is a convention for local development domains 
|

**How the full request flow works:**
```
Browser requests tissue-culture.local
        ↓
OS checks /etc/hosts → finds 127.0.0.1
        ↓
HTTP request sent to your own machine on port 80
        ↓
Nginx receives it → matches server_name tissue-culture.local
        ↓
Serves /var/www/tissue-culture/index.html
```

---

## Step 7 — Enable the Site

```bash
sudo ln -s /etc/nginx/sites-available/tissue-culture /etc/nginx/sites-enabled/
```


|
 Part 
|
 Meaning 
|
|
------
|
---------
|
|
`sudo`
|
 Root permission required to write in 
`/etc/nginx/`
|
|
`ln`
|
**
Link
**
 — creates a link from one path to another 
|
|
`-s`
|
**
Symbolic (soft) link
**
 — a pointer/shortcut to the original file 
|
|
`sites-available/tissue-culture`
|
 The source config file you just wrote 
|
|
`sites-enabled/`
|
 Nginx only reads configs from this directory at startup/reload 
|

> **Why two directories?**
> `sites-available/` holds all your configs. `sites-enabled/` holds only symlinks to active ones. To disable a site, delete its symlink — the config is preserved.

---

## Step 8 — Test Nginx Configuration

```bash
sudo nginx -t
```


|
 Part 
|
 Meaning 
|
|
------
|
---------
|
|
`nginx`
|
 Calls the Nginx binary directly 
|
|
`-t`
|
**
Test mode
**
 — checks for syntax errors without restarting the server 
|

**Expected output:**
```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

---

## Step 9 — Reload Nginx

```bash
sudo systemctl reload nginx
```


|
 Part 
|
 Meaning 
|
|
------
|
---------
|
|
`systemctl`
|
 The 
**
systemd service manager
**
 — controls system services on Ubuntu 
|
|
`reload`
|
 Re-reads config files 
**
without dropping existing connections
**
|
|
`nginx`
|
 The service to act on 
|


|
 Command 
|
 Behaviour 
|
|
---------
|
-----------
|
|
`systemctl reload nginx`
|
 Zero downtime config reload ✅ Preferred 
|
|
`systemctl restart nginx`
|
 Kills and restarts — drops active connections 
|

---

## Step 10 — Add SSL Certificate

For a local domain you cannot use Let's Encrypt (it requires a public domain). Instead, generate a **self-signed certificate**.

### 10.1 — Generate the Certificate

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/tissue-culture.key \
  -out /etc/ssl/certs/tissue-culture.crt
```

You will be prompted for details. Only **Common Name** matters — enter `tissue-culture.local`:

```
Country Name (2 letter code): IN
State or Province Name: Telangana
Locality Name: Hyderabad
Organization Name: Your Org
Common Name: tissue-culture.local
Email Address: you@example.com
```


|
 Flag 
|
 Meaning 
|
|
------
|
---------
|
|
`openssl req`
|
 Create a certificate request 
|
|
`-x509`
|
 Output a self-signed certificate instead of just a request 
|
|
`-nodes`
|
 No passphrase on the private key so Nginx can read it without a password prompt 
|
|
`-days 365`
|
 Certificate valid for 1 year 
|
|
`-newkey rsa:2048`
|
 Generate a new 2048-bit RSA private key alongside the cert 
|
|
`-keyout`
|
 Where to save the private key 
|
|
`-out`
|
 Where to save the certificate 
|

---

### 10.2 — Update Nginx Config for HTTPS

```bash
sudo nano /etc/nginx/sites-available/tissue-culture
```

Replace the entire contents with:

```nginx
# Redirect HTTP → HTTPS
server {
    listen 80;
    server_name tissue-culture.local;
    return 301 https://$host$request_uri;
}

# HTTPS server
server {
    listen 443 ssl;
    server_name tissue-culture.local;

    ssl_certificate     /etc/ssl/certs/tissue-culture.crt;
    ssl_certificate_key /etc/ssl/private/tissue-culture.key;

    root /var/www/tissue-culture;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```


|
 Directive 
|
 Meaning 
|
|
-----------
|
---------
|
|
`listen 443 ssl`
|
 Listen on port 443 (standard HTTPS) with SSL enabled 
|
|
`ssl_certificate`
|
 Path to your 
`.crt`
 certificate file 
|
|
`ssl_certificate_key`
|
 Path to your 
`.key`
 private key file 
|
|
`return 301 https://...`
|
 Permanently redirect any HTTP request to HTTPS 
|

---

### 10.3 — Test and Reload

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

### 10.4 — Trust the Certificate (Optional — removes browser warning)

```bash
sudo cp /etc/ssl/certs/tissue-culture.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates
```

**For Firefox specifically:** go to `about:preferences#privacy` → **View Certificates** → **Authorities** tab → **Import** → select `/etc/ssl/certs/tissue-culture.crt` → check *"Trust this CA to identify websites"*.

> Chrome and Firefox manage their own certificate stores separately from the OS, so you may still see a warning in those browsers until you import the cert manually.

---

## Result

Open any browser on this machine and visit:

```
https://tissue-culture.local
```

> Your browser may show a **"Your connection is not private"** warning for self-signed certs. Click **Advanced → Proceed to tissue-culture.local**. This is expected for local development — it does not mean your site is broken.

---

## Troubleshooting


|
 Problem 
|
 Fix 
|
|
---------
|
-----
|
|
`nginx -t`
 reports an error 
|
 Read the line number printed, open the config with 
`nano`
, and fix the typo 
|
|
 Browser shows 
*
"site can't be reached"
*
|
 Run 
`sudo systemctl status nginx`
 — check if it is running 
|
|
 Browser shows Nginx default page 
|
`server_name`
 in your config does not match the 
`/etc/hosts`
 entry — they must be identical 
|
|
 Permission denied when moving files 
|
 Prefix the command with 
`sudo`
|
|
 Old page cached in browser 
|
 Open in incognito or press 
`Ctrl+Shift+R`
|
|
 Port 80 already in use 
|
 Run 
`sudo systemctl stop apache2`
|
|
 SSL warning in browser 
|
 Manually import the 
`.crt`
 into your browser's trusted authorities (see Step 10.4) 
|

---

> **Moving to a real public domain?**
> Replace the self-signed cert with a free **Let's Encrypt** certificate:
> ```bash
> sudo apt install certbot python3-certbot-nginx
> sudo certbot --nginx -d yourdomain.com
> ```
> It auto-renews and browsers will trust it with no warnings.

---

*Platform: Ubuntu 24 LTS · Web Server: Nginx · SSL: Self-Signed (OpenSSL)*