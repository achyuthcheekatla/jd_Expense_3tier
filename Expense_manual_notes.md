# Expense Application Deployment Manual

## Overview

This document describes how to deploy the AWS three-tier Expense
application:

1.  **Database tier:** MySQL 8.0 on an EC2 instance.
2.  **Backend tier:** Node.js/Express application on an EC2 instance.
3.  **Frontend tier:** Nginx serving static content and reverse-proxying
    API requests.
4.  **Load balancer tier:** Nginx reverse proxy distributing incoming
    requests to the frontend EC2 instance.

> **Security note:** Do not use the example passwords or admin token in
> production. Replace all example credentials with strong, unique
> values. Store secrets in a root-owned environment file or a secrets
> manager, and do not commit them to source control. Restrict SSH access
> to trusted IP addresses. MySQL port 3306 should be reachable only from
> the backend security group.

------------------------------------------------------------------------

# 1. Database Setup

## 1.1 Create the Database Security Group

Create a security group for the database EC2 instance.

Configure inbound rules:

  Type             Port Source
  -------------- ------ ------------------------------------
  SSH                22 Your trusted administrator IP/CIDR
  MySQL/Aurora     3306 Backend EC2 security group

Do not expose MySQL port 3306 to the public internet.

## 1.2 Launch the Database EC2 Instance

1.  Launch an EC2 instance for the database.
2.  Attach the database security group.
3.  Connect to the instance using MobaXterm or your preferred SSH
    client.
4.  Record the instance's private IP address. The backend will use this
    address or its private DNS name to connect to MySQL.

## 1.3 Install MySQL Server

Switch to the root user and install MySQL:

``` bash
sudo su -
dnf install mysql-server -y

systemctl enable mysqld
systemctl start mysqld

systemctl status mysqld
```

## 1.4 Set the MySQL Root Password

Set a strong root password. The following is an example only; replace it
with a secure password:

``` bash
mysql_secure_installation --set-root-pass '<MYSQL_ROOT_PASSWORD>'
```

## 1.5 Verify the MySQL Installation

``` bash
mysql -u root -p
```

Enter the root password when prompted.

## 1.6 Test Remote Database Connectivity

From an authorized host, test a remote connection:

``` bash
mysql -h <MYSQL-SERVER-PRIVATE-IP> -u <MYSQL_USER> -p
```

Enter the password when prompted. Avoid placing passwords directly in
command-line arguments because they can be exposed in shell history or
process listings.

## 1.7 Verify Databases and Tables

From the MySQL prompt:

``` sql
SHOW DATABASES;
```

To inspect tables in the application database:

``` sql
USE transactions;
SHOW TABLES;
```

## 1.8 Database Security Group Verification

Ensure the database EC2 security group allows inbound TCP port **3306**
from the **backend EC2 security group** only.

The database should not accept public internet connections.

------------------------------------------------------------------------

# 2. Backend Setup

## 2.1 Create the Backend Security Group

Create a security group for the backend EC2 instance.

Typical inbound rules:

  Type           Port Source
  ------------ ------ ------------------------------------
  SSH              22 Your trusted administrator IP/CIDR
  Custom TCP     8080 Frontend EC2 security group

The backend should not expose port 8080 to the entire internet unless
there is a specific requirement.

## 2.2 Launch the Backend EC2 Instance

1.  Launch an EC2 instance for the backend.
2.  Attach the backend security group.
3.  Connect using MobaXterm or your preferred SSH client.
4.  Record the backend private IP address or configure a private DNS
    record for it.

## 2.3 Install Node.js 24

Disable the default Node.js module, enable Node.js 24, and install it:

``` bash
dnf module disable nodejs -y
dnf module enable nodejs:24 -y
dnf install nodejs -y

node -v
npm -v
```

Confirm that the installed Node.js version meets the application's
requirement (`>=24`).

## 2.4 Create the Application Directory

``` bash
mkdir -p /app
```

## 2.5 Create a Dedicated Application User

Create a system user to run the backend service:

``` bash
useradd --system --home /app --shell /sbin/nologin --comment "expense system user" expense
```

Verify the user:

``` bash
id expense
grep expense /etc/passwd
```

### Why use a system user?

A dedicated, non-login system user follows the principle of least
privilege:

-   **No interactive login:** `/sbin/nologin` prevents normal
    interactive logins.
-   **No password-based SSH access:** The account is intended to run a
    service, not for human administration.
-   **Reduced privileges:** The service runs under a dedicated identity
    rather than root.
-   **Process accountability:** Process listings show which account owns
    the backend process.

The application files must be readable by this user. Grant write
permissions only to directories that the application actually needs to
modify.

## 2.6 Download and Extract the Backend Application

Download the backend archive:

``` bash
curl -o /tmp/backend.tar.gz \
  https://raw.githubusercontent.com/daws-92s/expense-documentation/refs/heads/main/artifacts/expense-backend-v5.tar.gz
```

Extract the files directly into `/app`:

``` bash
cd /app
tar -xzf /tmp/backend.tar.gz
```

Set appropriate ownership and permissions. For example, if the
application does not need to modify its own source files:

``` bash
chown -R root:expense /app
find /app -type d -exec chmod 750 {} \;
find /app -type f -exec chmod 640 {} \;
```

Ensure the Node.js executable and required files remain accessible to
the `expense` user.

## 2.7 Install Application Dependencies

``` bash
cd /app
npm install
```

For repeatable deployments where a valid `package-lock.json` is
included, prefer:

``` bash
npm ci
```

## 2.8 Configure the Backend systemd Service

Create the service file:

``` bash
vim /etc/systemd/system/backend.service
```

Example service definition:

``` ini
[Unit]
Description=Expense Backend Service
After=network.target

[Service]
User=expense
Environment=DB_HOST=<MYSQL-SERVER-PRIVATE-IP-OR-DNS>
Environment=DB_USER=<MYSQL_APPLICATION_USER>
Environment=DB_PWD=<MYSQL_APPLICATION_PASSWORD>
Environment=DB_DATABASE=transactions
Environment=ADMIN_TOKEN=<STRONG_ADMIN_TOKEN>
ExecStart=/bin/node /app/index.js
SyslogIdentifier=backend
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Replace the placeholders with the database private IP/DNS name and the
actual application credentials.

For better secret management, move sensitive environment variables into
a protected environment file, such as `/etc/expense/backend.env`, owned
by root with permissions `600`, and reference it using
`EnvironmentFile=` in the service definition. Do not paste secrets into
tickets, chat messages, or logs.

### Admin token and optional rate-limit settings

-   `ADMIN_TOKEN` protects the **Delete All** operation. The UI requests
    this token.
-   A missing token results in HTTP `401 Unauthorized`.
-   An incorrect token results in HTTP `403 Forbidden`.
-   `RATE_LIMIT_MAX` controls the maximum write requests allowed in the
    configured window. The application default is `10`.
-   `RATE_LIMIT_WINDOW_SEC` controls the rate-limit window in seconds.
    The application default is `60`.
-   When the configured write-request limit is exceeded, the application
    can return HTTP `429 Too Many Requests`.

After creating or changing the service file, reload systemd and start
the backend:

``` bash
systemctl daemon-reload
systemctl enable backend
systemctl start backend
systemctl status backend --no-pager
```

View backend logs:

``` bash
journalctl -u backend -n 50 --no-pager
```

## 2.9 Load the Database Schema

Install the MySQL client on the backend EC2 instance:

``` bash
dnf install mysql -y
```

Load the schema using the application database user:

``` bash
mysql -h <MYSQL-SERVER-PRIVATE-IP-OR-DNS> \
  -u <MYSQL_APPLICATION_USER> -p transactions < /app/schema/backend.sql
```

Enter the database password when prompted.

## 2.10 Verify the Backend Health Check

Run:

``` bash
curl -i http://localhost:8080/health
```

Expected successful response:

``` json
{
  "status": "ok",
  "db": "up"
}
```

A successful response indicates that the backend is responding and its
database health check can connect to MySQL.

------------------------------------------------------------------------

# 3. Frontend Setup

## 3.1 Create the Frontend Security Group

Create a security group for the frontend EC2 instance.

Typical inbound rules:

  Type     Port Source
  ------ ------ ------------------------------------
  SSH        22 Your trusted administrator IP/CIDR
  HTTP       80 Load balancer EC2 security group

If the frontend is accessed directly without the load balancer, allow
port 80 from the intended client networks. For the load-balanced design,
prefer allowing port 80 from the load balancer security group only.

## 3.2 Launch the Frontend EC2 Instance

1.  Launch an EC2 instance for the frontend.
2.  Attach the frontend security group.
3.  Connect using MobaXterm or your preferred SSH client.
4.  Record the frontend private IP address.

The frontend serves static HTML, CSS, and JavaScript using Nginx. It
also acts as a reverse proxy, forwarding `/api/` requests to the backend
EC2 instance.

## 3.3 Install Nginx

``` bash
dnf install nginx -y
```

Enable and start Nginx:

``` bash
systemctl enable nginx
systemctl start nginx
systemctl status nginx --no-pager
```

Verify that the default Nginx page is accessible at:

``` text
http://<FRONTEND-PUBLIC-IP>/
```

## 3.4 Deploy Frontend Content

Remove the default Nginx web content:

``` bash
rm -rf /usr/share/nginx/html/*
```

Download the frontend archive:

``` bash
curl -o /tmp/frontend.tar.gz \
  https://raw.githubusercontent.com/daws-92s/expense-documentation/refs/heads/main/artifacts/expense-frontend-v5.tar.gz
```

Extract the files directly into the Nginx web root:

``` bash
cd /usr/share/nginx/html
tar -xzf /tmp/frontend.tar.gz
```

## 3.5 Configure the Nginx Reverse Proxy

Create the frontend Nginx configuration:

``` bash
vim /etc/nginx/default.d/expense.conf
```

Example configuration:

``` nginx
proxy_http_version 1.1;
proxy_set_header Host              $host;
proxy_set_header X-Real-IP         $remote_addr;
proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_connect_timeout 5s;
proxy_read_timeout    30s;

# Browser calls /api/transaction.
# Nginx strips the /api/ prefix because proxy_pass ends with /.
# The backend receives /transaction.
location /api/ {
    proxy_pass http://<BACKEND-PRIVATE-IP-OR-DNS>:8080/;
}

# Nginx server-status endpoint.
location = /health {
    stub_status;
    access_log off;
}

# 301 demo: permanent redirect.
location = /home {
    return 301 /;
}

# 302 demo: temporary redirect to external documentation.
location = /docs {
    return 302 https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status;
}

# 403 demo: deny access to the admin path.
location /admin {
    deny all;
}
```

Replace `<BACKEND-PRIVATE-IP-OR-DNS>` with the backend EC2 private IP
address or its private DNS name.

**Important Nginx configuration notes:**

-   The `/api/` location forwards API calls to the backend.
-   Because `proxy_pass` ends with `/`, Nginx replaces the matching
    `/api/` prefix when forwarding the request.
-   `stub_status` exposes Nginx status information; it is not the
    application's database health check. Restrict access to this
    endpoint in production.
-   The `location` blocks must be inside the appropriate Nginx `server`
    block. If `/etc/nginx/default.d/expense.conf` is included inside a
    server block, do not add another `server` block to that file.

Test the Nginx configuration and reload it:

``` bash
nginx -t
systemctl reload nginx
```

If Nginx is not running:

``` bash
systemctl enable nginx
systemctl start nginx
```

------------------------------------------------------------------------

# 4. Load Balancer Setup Using Nginx

This section configures a separate EC2 instance running Nginx as a
reverse proxy in front of the frontend EC2 instance.

## 4.1 Create the Load Balancer Security Group

Create a security group for the load balancer EC2 instance.

Typical inbound rules:

  Type     Port Source
  ------ ------ -------------------------------------------------
  SSH        22 Your trusted administrator IP/CIDR
  HTTP       80 `0.0.0.0/0` (if public HTTP access is required)

For production, use HTTPS on port 443 and configure a valid TLS
certificate.

The frontend EC2 security group should allow inbound TCP port 80 from
the load balancer EC2 security group only.

## 4.2 Launch the Load Balancer EC2 Instance

1.  Launch an EC2 instance for the Nginx load balancer.
2.  Attach the load balancer security group.
3.  Connect using MobaXterm or your preferred SSH client.

## 4.3 Install Nginx

``` bash
dnf install nginx -y
```

## 4.4 Deploy the Load Balancer Configuration

Back up the existing Nginx configuration before replacing it:

``` bash
cp -a /etc/nginx/nginx.conf /etc/nginx/nginx.conf.backup
```

Edit the Nginx configuration:

``` bash
vim /etc/nginx/nginx.conf
```

Use the following configuration, replacing the frontend private IP
placeholder:

``` nginx
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;

include /usr/share/nginx/modules/*.conf;

events {
    worker_connections 1024;
}

http {
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    access_log /var/log/nginx/access.log main;

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 4096;

    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    include /etc/nginx/conf.d/*.conf;

    # Forward requests to the frontend EC2 private IP.
    upstream my_frontend_cluster {
        server <FRONTEND-PRIVATE-IP>:80;
    }

    server {
        listen 80;
        listen [::]:80;
        server_name _;

        # 503 demo:
        # Uncomment the following line and reload Nginx.
        # return 503 "Service temporarily unavailable";

        location / {
            proxy_pass http://my_frontend_cluster;
            proxy_set_header Host              $host;
            proxy_set_header X-Real-IP         $remote_addr;
            proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_connect_timeout 5s;
            proxy_read_timeout 10s;
        }
    }
}
```

Replace `<FRONTEND-PRIVATE-IP>` with the frontend EC2 **private IP
address**, not its public IP.

For example, use the actual private address assigned to the frontend
instance (in the `172.31.x.x` range in this deployment).

### HTTP status-code demonstrations at the load balancer

-   **502 Bad Gateway:** Stop Nginx on the frontend EC2 instance or
    otherwise make the upstream unavailable. The load balancer cannot
    obtain a valid response from the upstream.
-   **503 Service Unavailable:** Uncomment the `return 503` directive in
    the load balancer server block and reload Nginx.
-   **504 Gateway Timeout:** Make the upstream take longer than the load
    balancer's `proxy_read_timeout` of 10 seconds. The load balancer
    returns a gateway timeout if it does not receive a timely response.

The frontend proxy has a 30-second read timeout, while the load balancer
has a 10-second read timeout. Therefore, a sufficiently slow upstream
response can time out at the load balancer first.

Use controlled tests in a non-production environment. Restore normal
configuration and service state after each demonstration.

## 4.5 Test and Start Nginx

Validate the configuration:

``` bash
nginx -t
```

Enable and start Nginx:

``` bash
systemctl enable nginx
systemctl start nginx
```

Check service status:

``` bash
systemctl status nginx --no-pager
```

If Nginx is already running after a configuration change, apply the new
configuration with:

``` bash
systemctl reload nginx
```

## 4.6 Verify Load Balancer Access

Open the following URL in a browser:

``` text
http://<LOAD-BALANCER-PUBLIC-IP>/
```

Confirm that the Expense Tracker UI loads.

Check Nginx access logs:

``` bash
tail -f /var/log/nginx/access.log
```

Check error logs if requests fail:

``` bash
tail -f /var/log/nginx/error.log
```

## 4.7 Load Balancer Security Group Verification

Verify the following security-group relationships:

-   Load balancer security group: inbound TCP 80 from the intended
    public client networks (or the internet if public access is
    required).
-   Frontend security group: inbound TCP 80 from the load balancer
    security group only.
-   Backend security group: inbound TCP 8080 from the frontend security
    group only.
-   Database security group: inbound TCP 3306 from the backend security
    group only.

------------------------------------------------------------------------

# 5. End-to-End Verification Checklist

Use this checklist after deploying all tiers.

## Database

-   [ ] MySQL service is enabled and running.
-   [ ] Database and application user exist.
-   [ ] Application schema is loaded.
-   [ ] Database security group allows TCP 3306 from the backend
    security group only.

## Backend

-   [ ] Node.js 24 is installed.
-   [ ] Application files are present under `/app`.
-   [ ] Backend runs under the dedicated `expense` system user.
-   [ ] Database connection settings are correct.
-   [ ] `backend.service` is enabled and running.
-   [ ] Port 8080 is reachable from the frontend security group.
-   [ ] `curl http://localhost:8080/health` returns a healthy response.

## Frontend

-   [ ] Nginx is enabled and running.
-   [ ] Frontend files are deployed under `/usr/share/nginx/html`.
-   [ ] Reverse proxy points to the backend private IP or private DNS
    name.
-   [ ] API requests are forwarded correctly.
-   [ ] Nginx configuration passes `nginx -t`.

## Load Balancer

-   [ ] Nginx is enabled and running.
-   [ ] Upstream points to the frontend private IP.
-   [ ] Load balancer can connect to frontend port 80.
-   [ ] Public access to the load balancer works.
-   [ ] Access and error logs are available.
-   [ ] Security groups permit only the required tier-to-tier traffic.

------------------------------------------------------------------------

# 6. Important Operational and Security Notes

1.  **Use private IPs for internal communication:** Frontend-to-backend
    and backend-to-database traffic should use private IP addresses or
    private DNS records.
2.  **Use Elastic IPs or stable AWS endpoints for public access:** An
    EC2 public IPv4 address can change after a stop/start operation. An
    Elastic IP provides a stable public address.
3.  **Protect credentials:** Use strong passwords and tokens. Do not
    store production secrets in source code or share them in
    documentation.
4.  **Use TLS:** Configure HTTPS for public browser access and TLS for
    database connections where appropriate.
5.  **Restrict security groups:** Allow each tier to communicate only
    with the required upstream or downstream security group.
6.  **Run services with least privilege:** Avoid running application
    processes as root.
7.  **Validate before applying:** Run `nginx -t` before reloading Nginx
    and `node --check` on changed JavaScript files before restarting the
    backend.
8.  **Monitor logs:** Use `journalctl -u backend` for backend service
    logs and `/var/log/nginx/` for Nginx logs.
9.  **Use repeatable deployments:** Keep application versions,
    configuration templates, and deployment steps under version control,
    excluding secrets.

------------------------------------------------------------------------

**End of Expense Application Deployment Manual**
