
# IB Series 1 - Capture The Flag (CTF) Writeup

A practical penetration testing walkthrough of the IB Series 1 Linux CTF machine, covering network enumeration, web enumeration, SSH credential discovery, initial access, privilege escalation, and flag retrieval.

---

## Project Overview

| Category | Details |
|---|---|
| Project Name | IB Series 1 |
| Assessment Type | Capture The Flag (CTF) |
| Target Machine | IB Series 1 |
| Target IP | 10.10.10.51 |
| Hostname | ian |
| Operating System | Ubuntu 14.04.5 LTS |
| Difficulty | CTF Lab |
| Assessment Approach | Black Box Penetration Testing |
| Author | Aleti Balaswamy |

### Assessment Objective

The objective of this assessment was to identify security weaknesses in the target Linux machine, obtain initial access, perform privilege escalation, and retrieve both user-level and root-level flags.

The assessment focused on identifying exposed services, discovering valid usernames, testing SSH authentication security, and examining sudo permissions.

---

## Target Information

### System Information

| Parameter | Identified Information |
|---|---|
| IP Address | 10.10.10.51 |
| Hostname | ian |
| Operating System | Ubuntu 14.04.5 LTS |
| SSH Service | OpenSSH 6.6.1p1 |
| Web Server | Apache 2.4.7 |
| Open Ports | 22, 80 |

### Discovered Services

| Port | Service | Version | Status |
|---|---|---|---|
| 22 | SSH | OpenSSH 6.6.1p1 | Open |
| 80 | HTTP | Apache 2.4.7 | Open |

---

## Tools & Technologies Used

- Kali Linux
- ARP Scan - Network Discovery
- Nmap - Port and Service Enumeration
- Hydra - SSH Password Auditing
- SSH - Remote Access
- GTFOBins - Privilege Escalation Reference
- Linux Commands - Post-Exploitation Enumeration

---

# Methodology

## 1. Network Enumeration

### 1.1 IP Address Discovery

The initial network enumeration was performed using ARP Scan to identify active hosts within the local network.

**Command:**

```bash
sudo arp-scan --localnet
```

The target machine was identified with the IP address `10.10.10.51`.

**Evidence:**

![IP Discovery](Screenshots/1.findingip.png)

### 1.2 Port and Service Enumeration

Nmap was used to identify open ports and determine the services running on the target machine.

**Command:**

```bash
nmap 10.10.10.51 -sV
```

**Results:**

- Port 22 - SSH (OpenSSH 6.6.1p1)
- Port 80 - HTTP (Apache 2.4.7)

**Evidence:**

![Service Scan](Screenshots/2.servicescan.png)

---

## 2. Web Enumeration

The target web application was accessed through a browser using the following URL:

`http://10.10.10.51`

During the assessment, a hint was discovered on the webpage. The hint was decoded using the NATO phonetic alphabet, which revealed the valid username `bell`.

**Identified Username:** `bell`

**Evidence:**

![Web Enumeration](Screenshots/3.webenumeration.png)

---

## 3. SSH Credential Discovery

After identifying the username, Hydra was used with the rockyou.txt wordlist to test SSH authentication.

**Command:**

```bash
hydra -l bell -P /usr/share/wordlists/rockyou.txt ssh://10.10.10.51
```

The authentication test successfully identified valid SSH credentials.

**Discovered Credentials (CTF Lab Only):**

| Parameter | Value |
|---|---|
| Username | bell |
| Password | shadow |

**Evidence:**

![Hydra](Screenshots/4.hydra.png)

---

## 4. Initial Access - SSH Login

The discovered credentials were used to establish an SSH connection to the target machine.

**Command:**

```bash
ssh bell@10.10.10.51
```

Successful authentication provided shell access to the target system as the `bell` user.

**Evidence:**

![SSH Login](Screenshots/5.ssh%20login.png)

---

## 5. User Flag Discovery

After obtaining initial access, the user's home directory was examined to locate the user flag.

**Commands:**

```bash
whoami
ls
cat userflag.txt
```

**User Flag:**

```text
f4e690f638c01bd8a19fb1349d40519c
```

**Evidence:**

![User Flag](Screenshots/6.userflag.png)

---

## 6. Privilege Escalation - Sudo Misconfiguration

After obtaining access as the `bell` user, sudo permissions were examined to identify commands that could be executed with elevated privileges.

**Command:**

```bash
sudo -l
```

The enumeration revealed that the user could execute `/usr/bin/find` with root privileges.

This configuration introduced a privilege escalation vulnerability because the `find` binary can execute additional commands.

The technique was verified using GTFOBins.

**Privilege Escalation Command:**

```bash
sudo find . -exec /bin/bash \; -quit
```

The command successfully provided a root shell.

**Evidence:**

![Sudo Rights](Screenshots/7.sudorights.png)

---

## 7. Root Flag Discovery

After successful privilege escalation, root access was verified using the `whoami` command.

The root directory was then accessed to locate and retrieve the root flag.

**Commands:**

```bash
whoami
cd /root
ls
cat rootflag.txt
```

**Root Flag:**

```text
c8aaf0f3189e000006c305bbfcbeb790
```

**Evidence:**

![Root Flag](Screenshots/8.rootflag.png)

---

# Security Assessment Findings

The assessment identified the following security weaknesses in the target environment.

## Finding 1: Information Disclosure Through Web Application

**Severity:** Medium

**Description:**

The publicly accessible webpage exposed a hint that helped identify a valid system username.

**Security Impact:**

- Reveals useful information about valid system accounts.
- Reduces the effort required for username enumeration.
- Can assist attackers in conducting targeted authentication attacks.

**Recommendation:**

- Remove sensitive hints and account-related information from publicly accessible pages.
- Avoid exposing internal usernames through web application content.
- Review application responses for unintended information disclosure.

---

## Finding 2: Weak SSH Authentication Credentials

**Severity:** High

**Description:**

The SSH service allowed password-based authentication using a weak password. Hydra successfully identified the password associated with the discovered username.

**Security Impact:**

- Unauthorized users may gain remote system access.
- Weak credentials increase the risk of brute-force and dictionary attacks.
- Successful authentication can provide an entry point for further attacks.

**Recommendation:**

- Enforce strong and unique passwords.
- Implement multi-factor authentication (MFA).
- Configure SSH rate limiting and login protection.
- Disable password authentication where practical and use SSH keys.
- Monitor authentication failures and suspicious login attempts.

---

## Finding 3: Excessive Sudo Privileges

**Severity:** Critical

**Description:**

The `bell` user was permitted to execute `/usr/bin/find` with root privileges.

Since `find` supports command execution, this unrestricted sudo permission could be abused to obtain a root shell.

**Security Impact:**

- Local privilege escalation.
- Unauthorized root-level access.
- Complete compromise of the target system.
- Potential access to sensitive system files and configurations.

**Recommendation:**

- Remove unrestricted sudo permissions for `/usr/bin/find`.
- Follow the principle of least privilege.
- Allow only essential commands through sudo.
- Regularly audit sudoers configurations.
- Avoid granting root privileges to binaries that support arbitrary command execution.

---

# Security Findings Summary

| ID | Security Finding | Severity |
|---|---|---|
| F-01 | Information Disclosure | Medium |
| F-02 | Weak SSH Credentials | High |
| F-03 | Excessive Sudo Privileges | Critical |

**Overall Assessment:**

The most significant weakness identified was the excessive sudo permission assigned to the `bell` user. This configuration allowed privilege escalation from a standard user account to root access.

The weak SSH password also exposed the system to unauthorized remote access.

---

# Overall Remediation Recommendations

The following security improvements are recommended to strengthen the target environment:

1. **Secure Web Applications:** Remove exposed usernames, sensitive hints, and unnecessary information from public-facing pages.

2. **Strengthen Authentication:** Enforce strong password policies, implement MFA, and protect SSH against repeated authentication attempts.

3. **Restrict Sudo Permissions:** Remove unrestricted execution permissions for dangerous binaries such as `find`.

4. **Apply Least Privilege:** Ensure users receive only the permissions required to perform their responsibilities.

5. **Monitor System Activity:** Review SSH authentication logs, sudo activity, and suspicious system commands.

6. **Regular Security Audits:** Perform periodic vulnerability assessments and configuration reviews to identify security weaknesses.

---

# Conclusion

The IB Series 1 assessment demonstrated how multiple security weaknesses can be combined to compromise a Linux system.

During this assessment:

- Identified the target machine and exposed services.
- Discovered a valid username through web enumeration.
- Identified weak SSH credentials using Hydra.
- Obtained initial access through SSH.
- Retrieved the user flag.
- Identified excessive sudo permissions.
- Successfully escalated privileges to root.
- Retrieved the root flag.

This CTF exercise provided practical experience in Linux enumeration, authentication security testing, SSH access, privilege escalation, and security remediation.

---

## Disclaimer

This repository is intended strictly for educational purposes, cybersecurity learning, and authorized penetration testing in controlled lab environments.

All testing activities documented here were performed against an intentionally vulnerable CTF machine. Do not perform similar activities against systems without explicit authorization.

---

**Author:** Aleti Balaswamy

**Focus Areas:** Linux Security | Vulnerability Assessment | Penetration Testing | Network Enumeration | Privilege Escalation
