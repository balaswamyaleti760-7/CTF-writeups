
# Reacher Machine – SQL Injection Bypass Authentication

## Project Overview

This project demonstrates a security assessment of the **Reacher machine** in an isolated training-lab environment. The assessment involved network service discovery, web directory enumeration, testing the administrative login functionality for SQL Injection (SQLi), obtaining SSH access using information discovered through the web application, and performing local privilege escalation by following clues identified on the target system.

> **Lab-use note:** This write-up is based on a controlled CTF/lab exercise. IP addresses have been redacted from the screenshots. Account passwords and the root flag are intentionally omitted from this public version.

## Target Information & Tools

**Machine:** Reacher                                                                                                  
**Target OS:** Linux                                                                                           
**Tools Used:** Nmap, DIRB, SSH                                       
**Category:** CTF – Web Application Security / Linux Privilege Escalation  
**Environment:** Authorized, isolated training-lab virtual machine (VirtualBox)  
**Status:** Completed – Successfully obtained administrative access, SSH user access, and root access.

## Vulnerability Details
| Item | Details |
|---|---|
| Vulnerability | SQL Injection – Authentication Bypass |
| Affected location | `/secrets/` – Admin Login |
| CVSS | **9.8 – Critical (CVSS v3.1)** |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Impact | Admin-panel access, SSH access, and root-level compromise |

## Assessment Methodology

### 1. Identify Open Services

Performed an Nmap scan against the target to identify open ports and running services.

![Nmap service scan](./Screenshots/01-nmap-scan.png)

### 2. Web Enumeration

The HTTP service was enumerated with DIRB. The scan identified the /secrets/ directory, which returned HTTP 200 and was selected for further inspection.

![DIRB directory enumeration](./Screenshots/02-directory-enumeration.png)

### 3. Admin Login Discovery

Browsing to /secrets/ displayed an Admin Login page containing username and password fields.

![Admin Login page](./Screenshots/03-admin-login-page.png)

### 4. Exploitation — SQL Injection Authentication Bypass

The username field was tested with a SQL-injection-style input to determine whether user-controlled input was being handled safely by the application's authentication logic.

![SQL Injection test](./Screenshots/04-sqli-test.png)

The application accepted the test input and displayed a successful administrative login message. The **Admin Panel** became accessible.

![Successful Admin Panel access](./Screenshots/05-admin-panel-access.png)

**Result:** Authentication bypass confirmed in the authorized lab environment.

### 5. Obtain SSH access

The Admin Panel displayed a clue involving Rocket and Groot. Following the clue identified credentials for the `rocket` account. The credential value is intentionally omitted from this public write-up.

The recovered account was used to establish an SSH session to the target. The shell prompt confirmed access as the `rocket` user.

![SSH access](./Screenshots/06-ssh-access.png)
**Result:** Authenticated SSH access and a low-privileged shell obtained.

### 6. Privilege escalation

The Rocket user's home directory contained a file named `thanos`. Its contents indicated that Gamora was looking for `dontread.txt`.

![Contents of the thanos clue](Screenshots/07-post-login-clue.png)

The `dontread.txt` file was located under `/usr/bin/`. Its contents referred to **“Hall of fame by william”** and indicated that the clue could help identify the root user's password. The password value is omitted.

![dontread.txt clue](Screenshots/08-local-file-clue.png)

### 7. Root Access Verification

Following the supplied clue led to successful root login in the lab. The root shell and the presence of `rootflag.txt` confirmed root-level access. The flag value is redacted.

![09-root-access-redacted.png](Screenshots/09-root-access-redacted.png)

**Result:** Full root-level access obtained in the training environment.


## Impact

The SQL Injection vulnerability allowed an attacker to bypass the Admin Login and gain unauthorized access to the Admin Panel. Information exposed in the panel led to SSH access through the `rocket` account. Further enumeration enabled root-level access.

Root access provided full control over the server and access to sensitive files. An attacker could potentially read, modify, or delete data, change system configurations, create unauthorized accounts, or disrupt services.

Overall, this vulnerability chain could result in complete compromise of the Reacher machine.

## Remediation

1. Use **parameterized queries** or **prepared statements** to prevent SQL Injection.
2. Implement proper input validation for all user-supplied data.
3. Use strong, unique passwords and securely hash stored passwords.
4. Restrict SSH access and enforce the principle of least privilege for user accounts.
5. Protect sensitive files and information, and perform regular security testing.

## Final key outcomes
This project demonstrates practical knowledge of:

- Identified open services using Nmap.
- Enumerated web directories using DIRB.
- Identified and demonstrated SQL Injection in a login form.
- Understood how an authentication bypass can expose further access paths.
- Practiced SSH access and Linux privilege-escalation investigation.
- Reviewed the impact and remediation of a chained vulnerability.

----

**Disclaimer :** This assessment was carried out in an authorized, isolated training-lab environment. No production systems or third-party assets were involved.
