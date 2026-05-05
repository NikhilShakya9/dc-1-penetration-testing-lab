# Vulnerability Assessment & Root Compromise: VulnHub DC-1

## Objective
The goal of this assessment was to perform a complete internal penetration test on a simulated on-premise Linux server (DC-1). The engagement required mapping the attack surface, identifying misconfigurations, gaining an initial foothold, and escalating privileges to absolute root control.

## Phase 1: Reconnaissance & Enumeration
The target was located on the local NAT network. Active scanning was performed to identify open ports and running services.

**Nmap Command:**
`sudo nmap -sV -sC -oN dc1_nmap_results.txt <Target-IP>`

**Findings:**
* Port 22: SSH (OpenSSH 6.0p1) - *Ignored*
* Port 111: rpcbind - *Ignored*
* Port 80: HTTP (Apache 2.2.22) - **Targeted**

The default Nmap scripts (`-sC`) successfully enumerated the web server and identified the Content Management System as **Drupal 7**.

<img width="1083" height="783" alt="dc 1 nmap scan result" src="https://github.com/user-attachments/assets/243df9df-f20b-4a3c-9bf0-c044357d0faf" />


## Phase 2: Initial Foothold (Weaponization)
Drupal 7 is famously vulnerable to a pre-authenticated remote code execution exploit known as "Drupalgeddon" (CVE-2014-3704). 

Using the Metasploit Framework, the exploit was armed and fired at the target.

**Metasploit Execution:**
1. `use exploit/multi/http/drupal_drupageddon`
2. `set RHOSTS <Target-IP>`
3. `run`

The exploit successfully bypassed authentication and provided a reverse shell. Running the `whoami` command confirmed access as the low-privileged `www-data` user.

<img width="498" height="149" alt="dc 1 python " src="https://github.com/user-attachments/assets/0b194656-d5ad-4679-888e-ec3eee3f0a12" />
 

## Phase 3: Privilege Escalation (SUID Misconfiguration)
To gain administrative control, the file system was enumerated for binaries with misconfigured SUID permissions. 

**The Hunt:**
`find / -perm -4000 -type f 2>/dev/null`

The enumeration revealed that the `/usr/bin/find` command had been incorrectly assigned SUID root privileges. Because the `find` command includes an `-exec` flag, it can be abused to spawn a root-level shell. 

To stabilize the messy terminal before the exploit, a Python TTY upgrade was executed:
`python -c 'import pty; pty.spawn("/bin/bash")'`

**The Root Strike:**
The `find` command was forced to execute a bash shell, preserving the SUID root permissions (`-p`):
`/usr/bin/find /etc/passwd -exec /bin/bash -p \;`

**Verification:**
Executing `whoami` confirmed successful privilege escalation to `root`. Absolute control over the infrastructure was achieved.

<img width="827" height="240" alt="dc 1 root outuput with new python command" src="https://github.com/user-attachments/assets/60566d55-88d7-4c9c-80d2-0a25d7129d6f" />

## Mitigation Recommendations :

Patch Management: Immediately update the Drupal CMS to the latest stable release to mitigate the CVE-2014-3704 remote code execution vulnerability.

Principle of Least Privilege: Remove the SUID bit from the /usr/bin/find binary using the command chmod -s /usr/bin/find to prevent low-privileged service accounts from spawning administrative shells.
