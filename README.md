## Run the signalling server

```bash
npm install
npx tsc
node build/app.js
```

Optionally, run ESLint to keep the code clean:  

```bash
npx eslint --fix
```

## TURN server integration

Edit `users.json` to add entries.  
On a successful login via the route `v1/api/login`, the user is redirected to the web application with the corresponding TURN credentials initialized in the settings.  

This mechanism is based on coturn's `lt-cred-mech`. The `static-auth-secret` from `/etc/turnserver.conf` must be duplicated in `users.json`.  

Refer to popular LLMs for help setting up `coturn`.  

## Cloudflare Turnstile

Optionally, to protect the login page, set the following environment variables before running `node build/app.js`:  

```bash
export TURNSTILE_SITE_KEY="the-public-key"
export TURNSTILE_SECRET="the-secret-key"
```

## NGINX configuration

The following goes inside the `server` block:  

```nginx
    location ~ /api/login$ {
        limit_req zone=login_limit burst=3 nodelay;
        limit_req_status 429;

        proxy_http_version      1.1;
        proxy_pass              http://127.0.0.1:3000;
        proxy_redirect off;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_read_timeout 6000;
        proxy_send_timeout 6000;
        proxy_connect_timeout 6000;
    }

    location ~ /api {
        proxy_http_version      1.1;
        proxy_pass              http://127.0.0.1:3000;
        proxy_redirect off;

        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_read_timeout 6000;
        proxy_send_timeout 6000;
        proxy_connect_timeout 6000;
    }

    root /var/www/meetupstation-web;
```

The login block with `location ~ /api/login$` is treated separately for two reasons:  
1. NGINX rate limiting  

   ```nginx
           limit_req zone=login_limit burst=3 nodelay;
           limit_req_status 429;
   ```
2. Cloudflare Turnstile integration  

   ```nginx
           proxy_set_header Host $host;
   ```

Otherwise, a single `location` block for `~ /api` would have been enough.  

Finally, `root` points to the web application, `meetupstation-web`, which serves the static content.  

Consider adding the following to the beginning of each `location` block to relax the CORS settings when testing the web application on localhost:  

```nginx
        add_header Access-Control-Allow-Origin "*" always;
        add_header Access-Control-Allow-Methods "POST, OPTIONS" always;
        add_header Access-Control-Allow-Headers "*" always;

        if ($request_method = OPTIONS) {
            return 204;
        }
```
