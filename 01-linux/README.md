

# IB Series 1 – Linux CTF | Penetration Testing Report

![Category](https://img.shields.io/badge/Category-Penetration%20Testing-blue)
![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-black)
![Focus](https://img.shields.io/badge/Focus-Privilege%20Escalation-red)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## Project Overview

This project demonstrates a practical penetration testing assessment performed against the IB Series 1 Linux machine in an authorized CTF lab environment.

The objective was to identify exposed services, enumerate the target system, discover valid authentication credentials, gain initial access, and perform privilege escalation to obtain root-level access.

The assessment involved network discovery, service enumeration, web reconnaissance, SSH password testing, Linux privilege escalation, and post-exploitation analysis.

The assessment successfully identified multiple security weaknesses that allowed access to the target system and complete privilege escalation.

---

## 1. Target Information

| Parameter | Details |
|---|---|
| Machine Name | IB Series 1 |
| IP Address | 10.10.10.51 |
| Hostname | ian |
| Operating System | Ubuntu 14.04.5 LTS |
| Open Ports | 22, 80 |
| SSH Service | OpenSSH 6.6.1p1 |
| Web Server | Apache 2.4.7 |
| Initial Access | SSH |
| Privilege Escalation | Sudo Misconfiguration |
| Final Access | Root |

---

## 2. Tools & Technologies

The following tools were used during the assessment:

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration Testing Environment |
| ARP Scan | Network Discovery |
| Nmap | Port and Service Enumeration |
| Web Browser | Web Application Reconnaissance |
| Hydra | SSH Authentication Testing |
| SSH | Remote System Access |
| GTFOBins | Linux Privilege Escalation Reference |

---

## 3. Identified Security Weaknesses

The following security weaknesses were identified during the assessment.

| ID | Security Finding | Severity |
|---|---|---|
| F-01 | Username information exposed through a web application hint | Low |
| F-02 | Weak SSH password allowing password-based access | High |
| F-03 | Excessive sudo permissions assigned to the `find` binary | Critical |

*Severity ratings are indicative assessment ratings based on the observed impact in this lab environment.*

---

## 4. Vulnerability Assessment & Exploitation

### 4.1 Network Discovery

**Objective:** Identify active devices in the local network.

Command:

```bash
sudo arp-scan --localnet
```

The target machine was discovered with the IP address `10.10.10.51`.

**Evidence:**

![IP Discovery](Screenshots/1.findingip.png)

---

### 4.2 Port & Service Enumeration

**Objective:** Identify open ports and running services.

Command:

```bash
nmap 10.10.10.51 -sV
```

**Identified Services:**

| Port | Service | Version |
|---|---|---|
| 22 | SSH | OpenSSH 6.6.1p1 |
| 80 | HTTP | Apache 2.4.7 |

The scan identified SSH and HTTP services running on the target machine.

**Evidence:**

![Nmap Service Scan](Screenshots/2.servicescan.png)

---

### 4.3 Web Application Enumeration

**Objective:** Identify useful information exposed by the web application.

Target URL:

http://10.10.10.51

A hint was discovered on the webpage. By decoding the hint using the NATO phonetic alphabet, the valid username `bell` was identified.

**Security Finding:** Information Disclosure.

**Evidence:**

![Web Enumeration](Screenshots/3.webenumeration.png)

---

### 4.4 SSH Authentication Testing

**Objective:** Identify weak SSH credentials.

Hydra was used with the rockyou.txt wordlist to test SSH authentication in the authorized lab environment.

Command:

```bash
hydra -l bell -P /usr/share/wordlists/rockyou.txt ssh://10.10.10.51
```

**Discovered Lab Credentials:**

- Username: `bell`
- Password: `shadow`

The weak password allowed successful SSH authentication.

**Security Finding:** Weak Password Policy.

**Evidence:**

![Hydra Password Discovery](Screenshots/4.hydra.png)

---

### 4.5 Initial Access – SSH Login

The discovered credentials were used to establish an SSH connection.

Command:

```bash
ssh bell@10.10.10.51
```

Successful authentication provided shell access to the target system as the `bell` user.

**Evidence:**

![SSH Login](Screenshots/5.ssh%20login.png)

---

### 4.6 User Flag Retrieval

After obtaining initial access, the user's home directory was examined.

Commands:

```bash
whoami
cat userflag.txt
```

The user flag was successfully retrieved.

**User Flag:**

```text
f4e690f638c01bd8a19fb1349d40519c
```

**Evidence:**

![User Flag](Screenshots/6.userflag.png)

---

### 5 Privilege Escalation – Sudo Misconfiguration

**Objective:** Identify possible privilege escalation paths.

The following command was executed to inspect the user's sudo permissions.

```bash
sudo -l
```

The assessment revealed that the `bell` user was permitted to execute `/usr/bin/find` with root privileges.

The GTFOBins reference was used to identify the privilege escalation technique.

Command:

```bash
sudo find . -exec /bin/bash \; -quit
```

The command successfully provided a root shell.

**Security Finding:** Excessive Sudo Privileges.

**Impact:** An unprivileged user with access to the vulnerable sudo configuration could obtain root-level access, resulting in complete system compromise.

**Evidence:**

![Sudo Privileges](Screenshots/7.sudorights.png)

---

### 5.1 Root Flag Retrieval

After successful privilege escalation, root access was verified.

Commands:

```bash
whoami
cd /root
ls
cat rootflag.txt
```

The `whoami` command confirmed root-level access.

The root flag was successfully retrieved.

**Root Flag:**

```text
c8aaf0f3189e000006c305bbfcbeb790
```

**Evidence:**

![Root Flag](Screenshots/8.rootflag.png)

---
## 6. Security Impact

The identified security weaknesses could allow an attacker to compromise the target Linux system.

- **Unauthorized Access:** Weak SSH credentials could allow unauthorized remote access to the system.
- **Account Compromise:** Exposed username information could help attackers identify valid system accounts.
- **Privilege Escalation:** Excessive sudo permissions could allow a standard user to obtain root-level access.
- **Sensitive Information Exposure:** Root-level access could expose confidential files, system configurations, and other sensitive information.
- **Complete System Compromise:** Combining these weaknesses could result in full control of the target machine, affecting system confidentiality, integrity, and availability.


## 7. Remediation Recommendations

The following security improvements are recommended to prevent similar vulnerabilities:

1. **Secure Web Applications:** Remove sensitive information and account-related hints from publicly accessible pages.
2. **Strengthen Authentication:** Enforce strong, unique passwords and implement appropriate SSH authentication protections.
3. **Secure SSH Configuration:** Prefer key-based authentication and restrict remote login access.
4. **Review Sudo Permissions:** Remove unnecessary privileged access to binaries such as `find`.
5. **Apply Least Privilege:** Grant users only the permissions required to perform their responsibilities.
6. **Continuous Security Auditing:** Perform regular vulnerability assessments and configuration reviews.
7. **Monitor System Activity:** Monitor authentication failures, SSH access, and privileged command execution.

---

## Final Result

The penetration testing assessment was successfully completed within the authorized CTF lab environment.

**Key Outcomes:**

- Identified exposed network services through enumeration.
- Discovered a valid username through web enumeration.
- Identified weak SSH credentials.
- Successfully obtained initial access to the Linux system.
- Identified excessive sudo privileges.
- Successfully escalated privileges from a standard user to root.
- Retrieved both user and root flags.

**Overall Result:** Successful privilege escalation and complete system compromise were achieved within the authorized CTF lab environment.


## Conclusion

This assessment provided practical experience in Linux penetration testing, network enumeration, authentication security testing, SSH exploitation, and privilege escalation.

The exercise demonstrated how weak credentials, information disclosure, and excessive sudo permissions can be combined to compromise a Linux system.

It also highlighted the importance of strong authentication, secure system configurations, least-privilege access, and continuous security monitoring.

---

## Disclaimer

This project is intended strictly for educational purposes, cybersecurity learning, and authorized penetration testing environments.

All testing activities were performed against an intentionally vulnerable CTF lab machine. Do not perform similar testing against systems without proper authorization.

---

**Focus Areas:** Linux Security | Vulnerability Assessment | Penetration Testing | Privilege Escalation
