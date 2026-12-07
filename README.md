
# Root Cause Analysis (RCA)
## AWS Route 53 DNS Resolution Issue – Expense Application

**Project:** AWS Three-Tier Expense Application  
**Affected Component:** Frontend EC2 / Route 53 DNS  
**Domain:** `expensefrnted.expense.online`  
**Status:** Resolved

---

### 1. Problem Statement

The Expense application frontend was accessible using its EC2 public IP address, but users could not access the application through the configured domain name in a web browser.

The frontend EC2 instance had the following IP configuration:

| Parameter | Value |
|---|---|
| Public IP | `3.90.86.000` |
| Private IP | `000.31.30.00` |
| DNS Name | `expensefrnted.expense.online` |

The Route 53 DNS A record was configured with the EC2 private IP address (`000.31.30.00`) instead of its public IP address.

As a result, DNS resolution returned a private IP address, which is not directly reachable from the public internet.

### 2. Impact

- Application access through the public IP address was working.
- DNS resolution was successful, but returned an incorrect IP for public access.
- Users accessing the domain from outside the AWS VPC could not reach the frontend.
- The issue affected domain-based access to the Expense application.

### 3. Initial Troubleshooting

**Test 1: Access using public IP**

Command:
```bash
curl http://3.90.86.000/
```

Result: Successful. The frontend HTML response was received.

**Test 2: Access using domain name**

Command:
```bash
curl http://expensefrnted.expense.online/
```

Result: The HTML response was received from the testing environment.

**Test 3: DNS lookup using the default DNS resolver**

Command:
```bash
nslookup expensefrnted.expense.online
```

Result:
```text
Server: 000.31.0.2
Address: 000.31.0.2#53

Name: expensefrnted.expense.online
Address: 000.31.30.00
```

**Test 4: DNS lookup using Google DNS**

Command:
```bash
nslookup expensefrnted.expense.online 8.8.8.8
```

Result:
```text
Name: expensefrnted.expense.online
Address: 000.31.30.00
```

Both DNS resolvers returned the same private IP address, confirming that the DNS record itself was configured with the private IP.

### 4. Root Cause Analysis

The root cause was an incorrect A record configuration in AWS Route 53.

The domain `expensefrnted.expense.online` was pointing to:

```text
000.31.30.00
```

This is an RFC 1918 private IPv4 address.

Private IP addresses are used for internal communication within private networks and are not directly routable over the public internet.

The correct public DNS configuration required the frontend EC2 public IP address.

**Root Cause:** Route 53 DNS A record was pointing to the EC2 private IP instead of the public IP.

### 5. Corrective Action

The Route 53 DNS record was corrected.

Updated configuration:

| Setting | Correct Value |
|---|---|
| Hosted Zone | `expense.online` |
| Record Name | `expensefrnted` |
| Record Type | A |
| Routing Policy | Simple |
| Record Value | `3.90.86.000` |

The DNS record was updated to point to the frontend EC2 public IP address.

### 6. Verification After Fix

DNS resolution was verified again using:

```bash
nslookup expensefrnted.expense.online 8.8.8.8
```

Expected result:

```text
Name: expensefrnted.expense.online
Address: 3.90.86.000
```

Application access was also tested using:

```bash
curl -I http://expensefrnted.expense.online/
```

The application was subsequently accessible through the domain name in the browser.

**Final Status: Resolved – DNS domain access working successfully.**

### 7. Preventive Measures

1. Use an Elastic IP for EC2 instances that require a stable public IP address.
2. Ensure public Route 53 hosted zones point to public IP addresses or appropriate public AWS endpoints.
3. Use private hosted zones and private IP records only for internal VPC communication.
4. Verify DNS resolution using multiple resolvers, such as the default resolver and Google DNS.
5. Validate domain access from an external network, not only from inside the EC2 instance.
6. Monitor DNS records and EC2 public IP assignments whenever infrastructure changes.

### 8. Lessons Learned

- DNS resolution can succeed even when the returned IP address is unsuitable for the intended network access.
- A successful `nslookup` does not necessarily mean that an application is reachable.
- Public and private IP addresses serve different networking purposes.
- Testing from both inside and outside the AWS VPC helps identify DNS and routing issues.

### 9. Final Conclusion

The issue was caused by an incorrect Route 53 A record configuration.

The DNS record was initially pointing to the frontend EC2 private IP address (`000.31.30.00`). Updating the record to the EC2 public IP address (`3.90.86.000`) resolved the issue.

The Expense application is now accessible through:

`http://expensefrnted.expense.online/`

**RCA Status: Closed**


# Root Cause Analysis (RCA)
## AWS Expense Application – Backend Health Check and MySQL Connectivity Issue

**Project:** AWS Three-Tier Expense Application  
**Affected Components:** Backend EC2, Node.js, MySQL 8.0  
**Backend Service:** `backend.service`  
**Backend Port:** `8080`  
**Database Port:** `3306`  
**Status:** Resolved

---

### 1. Problem Statement

The Expense application backend service was running on the backend EC2 instance, but its health-check endpoint was returning HTTP 503 (Service Unavailable).

The health-check endpoint was expected to verify connectivity between the Node.js backend application and the MySQL database hosted on a separate EC2 instance.

Initial health-check response:

```json
{
  "status": "degraded",
  "db": "down",
  "error": "connect ETIMEDOUT"
}
```

Although the backend service was running, it could not successfully establish a database connection.

### 2. Infrastructure Details

| Component | Configuration |
|---|---|
| Backend EC2 Private IP | `000.31.24.158` |
| Backend EC2 Public IP | `54.145.18.165` |
| Backend Application | Node.js / Express |
| Backend Port | `8080` |
| Database EC2 Private IP | `000.31.28.0` |
| Database Service | MySQL 8.0 |
| Database Port | `3306` |
| Node.js MySQL Driver | `mysql2@3.26.1` |
| Database Authentication | `caching_sha2_password` |

### 3. Initial Troubleshooting

#### 3.1 Backend Service Status

Command:

```bash
sudo systemctl status backend
```

Result: Backend service was active and running.

#### 3.2 Backend Health Check

Command:

```bash
curl -i http://localhost:8080/health
```

Initial response:

```json
{
  "status": "degraded",
  "db": "down",
  "error": "connect ETIMEDOUT"
}
```

This indicated that the application was unable to establish a database connection.

#### 3.3 Database DNS Verification

Command:

```bash
nslookup expensedb.expense.online
```

Result:

```text
Name: expensedb.expense.online
Address: 000.31.28.0
```

DNS resolution was successful.

#### 3.4 MySQL Service Verification

On the database EC2 instance:

```bash
sudo systemctl status mysqld
```

Result: MySQL 8.0 service was active and running.

Port verification:

```bash
sudo ss -lntp | grep 3306
```

Result: MySQL was listening on port 3306.

#### 3.5 Network Connectivity Verification

From the backend EC2 instance:

```bash
nc -vz -w 5 000.31.28.0 3306
```

Result:

```text
Ncat: Connected to 000.31.28.0:3306.
```

This confirmed that TCP connectivity between the backend and database EC2 instances was working.

### 4. Root Cause Analysis

After network connectivity was confirmed, the health-check endpoint returned a different error.

The error indicated:

```text
Server requested authentication using caching_sha2_password,
which needs the server's RSA public key.
```

The database was using MySQL 8's `caching_sha2_password` authentication mechanism.

The Node.js backend was using the `mysql2` package, version `3.26.1`.

The MySQL connection pool in `TransactionService.js` did not initially have a configuration for retrieving or supplying the trusted RSA public key.

Therefore, the database TCP connection succeeded, but authentication failed during the MySQL connection handshake.

**Primary Root Cause:** MySQL 8 authentication was not completing successfully because the Node.js MySQL client lacked the required secure RSA public-key or TLS configuration.

### 5. Application Code Changes

The database connection configuration was located in:

```text
/app/TransactionService.js
```

Original connection pool:

```javascript
const dbcreds = require('./DbConfig');
const mysql = require('mysql2');

const pool = mysql.createPool({
    host     : process.env.DB_HOST || dbcreds.DB_HOST,
    user     : process.env.DB_USER || dbcreds.DB_USER,
    password : process.env.DB_PWD || dbcreds.DB_PWD,
    database : process.env.DB_DATABASE || dbcreds.DB_DATABASE,
    waitForConnections : true,
    connectionLimit    : 10,
    connectTimeout     : 5000
});
```

A configuration option was added to permit RSA public-key retrieval:

```javascript
const pool = mysql.createPool({
    host     : process.env.DB_HOST || dbcreds.DB_HOST,
    user     : process.env.DB_USER || dbcreds.DB_USER,
    password : process.env.DB_PWD || dbcreds.DB_PWD,
    database : process.env.DB_DATABASE || dbcreds.DB_DATABASE,
    waitForConnections : true,
    connectionLimit    : 10,
    connectTimeout     : 5000,
    allowPublicKeyRetrieval: true
});
```

**Purpose of the change:**

The `allowPublicKeyRetrieval` option allows the MySQL client to retrieve the server's RSA public key during authentication when TLS is not configured.

This resolved the authentication handshake problem in the private-network demo environment.

**Security consideration:** This setting without TLS introduces a public-key substitution risk. For production deployments, configure TLS with certificate verification or provide a trusted, pinned MySQL server public key.

### 6. Additional Issue Encountered – JavaScript Syntax Error

After adding the new connection option, the backend service failed to start.

Error:

```text
/app/TransactionService.js:12

allowPublicKeyRetrieval: true

SyntaxError: Unexpected identifier
```

**Root Cause:**

A comma was missing after the `connectTimeout` property.

Incorrect code:

```javascript
connectTimeout : 5000
allowPublicKeyRetrieval: true
```

Corrected code:

```javascript
connectTimeout : 5000,
allowPublicKeyRetrieval: true
```

The syntax was validated using:

```bash
node --check TransactionService.js
```

After correcting the syntax, the backend service was restarted:

```bash
sudo systemctl restart backend
```

Service status was verified:

```bash
sudo systemctl status backend --no-pager
```

### 7. Final Health Check Verification

Command:

```bash
curl -i http://localhost:8080/health
```

Final response:

```text
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
```

Response body:

```json
{
  "status": "ok",
  "db": "up"
}
```

This confirmed:

- Backend Node.js application was running.
- Express health-check endpoint was responding.
- Backend-to-database TCP connectivity was working.
- MySQL authentication was successful.
- Database health check returned a successful response.

### 8. Corrective Actions Completed

| No. | Action | Status |
|---|---|---|
| 1 | Verified backend systemd service | Completed |
| 2 | Checked backend health endpoint | Completed |
| 3 | Verified database DNS resolution | Completed |
| 4 | Verified MySQL service status | Completed |
| 5 | Verified MySQL port 3306 connectivity | Completed |
| 6 | Identified MySQL 8 authentication issue | Completed |
| 7 | Updated MySQL connection configuration | Completed |
| 8 | Corrected JavaScript syntax error | Completed |
| 9 | Restarted backend service | Completed |
| 10 | Verified HTTP 200 health-check response | Completed |

### 9. Preventive Measures

1. Use TLS for backend-to-database communication.
2. Avoid enabling unencrypted public-key retrieval in production.
3. Keep Node.js and MySQL driver versions compatible and updated.
4. Validate JavaScript syntax before restarting systemd services.
5. Monitor backend service logs using `journalctl`.
6. Configure appropriate systemd restart policies.
7. Monitor database availability through application health checks.
8. Keep database credentials in a protected environment file rather than hardcoding them in application code or exposing them in logs.
9. Restrict MySQL port 3306 access to the backend EC2 security group.

### 10. Lessons Learned

- A running backend service does not necessarily mean the database connection is healthy.
- DNS resolution, TCP connectivity, and database authentication are separate troubleshooting layers.
- MySQL 8 uses `caching_sha2_password` by default, which requires appropriate client authentication configuration.
- Application configuration changes must be syntax-validated before restarting services.
- Health-check endpoints are useful for identifying application and database availability issues independently.

### 11. Final Conclusion

The backend health-check failure was caused by an unsuccessful MySQL 8 authentication handshake between the Node.js backend and the database server.

Network connectivity was verified successfully. The issue was resolved by updating the MySQL connection pool configuration in `TransactionService.js` and correcting a JavaScript syntax error introduced during the modification.

The final health-check endpoint returned HTTP 200 OK with:

```json
{
  "status": "ok",
  "db": "up"
}
```

The AWS Expense application's backend and MySQL database are now communicating successfully.

**RCA Status: Closed – Resolved and Verified.**

mysql -h expensedb.expense.online -u root -pExpenseApp@1 < /app/schema/backend.sql


Error:

[ root@ip-000-31-24-158 /app ]# mysql -h 000.31.28.0 -u root -pExpenseApp@1 < /app/schema/backend.sql
mysql: [Warning] Using a password on the command line interface can be insecure.

54.145.18.165 | 000.31.24.158 | t3.micro | null
[ root@ip-000-31-24-158 /app ]# curl http://localhost:8080/health
{"status":"degraded","db":"down","error":"Server requested authentication using caching_sha2_password, which needs the server's RSA public key. Retrieving that key over a connection without TLS lets anyone on the network path substitute their own key and recover the password, so it is disabled by default. Connect over TLS (`ssl` option), provide the trusted key with the `serverPublicKey` option, or set `allowPublicKeyRetrieval` to `true` to accept this risk."}


Solution : above health is failed due to the execution of backed.sql file by using the user root;
but where as backend.service file was configured with expense user. so it is getting failed
