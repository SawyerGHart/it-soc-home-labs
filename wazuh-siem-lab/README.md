# Wazuh SIEM Home Lab

## Overview

In this lab I built a working **SIEM (Security Information and Event Management)** environment using **Wazuh**, a free and open-source security platform. I deployed the Wazuh server on an Ubuntu virtual machine, connected a Windows 11 client as a monitored endpoint, and tested a real detection by generating failed logon attempts and finding the alerts in the Wazuh dashboard.

My first attempt at this lab failed, so this write-up also covers how I found the root cause and rebuilt the server so the install finished with zero errors.

## Tools Used

- **Oracle VirtualBox:** virtualization
- **Ubuntu Server 24.04.5 LTS (Long Term Support):** Wazuh server operating system
- **Wazuh 4.14:** SIEM (indexer, server, and dashboard)
- **Windows 11 Enterprise (CLIENT01):** monitored endpoint
- **Windows Server 2022 (DomainController01):** domain controller from my [Active Directory lab](../active-directory-lab)

## Lab Environment

| VM (Virtual Machine) | Operating System | IP Address | Role |
|---|---|---|---|
| WazuhServer | Ubuntu Server 24.04.5 | 192.168.10.30 | Wazuh indexer, server, and dashboard |
| CLIENT01 | Windows 11 Enterprise | 192.168.10.20 | Monitored endpoint (Wazuh agent 001) |
| DomainController01 | Windows Server 2022 | 192.168.10.10 | Domain controller for lab.local |

All VMs share a VirtualBox internal network called **labnet** (192.168.10.0/24). WazuhServer also has a **NAT (Network Address Translation)** adapter for internet access to download packages.

**WazuhServer specs:** 8 GB RAM (Random Access Memory), 4 CPUs (Central Processing Units), 60 GB disk

---

## Part 1: Building the Wazuh Server VM

I created a new VM in VirtualBox with 8 GB RAM and 4 CPUs, which meets Wazuh's recommended hardware for up to 25 agents. I turned off VirtualBox's unattended installation so I could set the network and disk settings by hand.

![VM settings](01-vm-settings.png)

**Network adapters:**
- **Adapter 1: NAT** for internet access, with a port forwarding rule (host port 2222 to guest port 22) for SSH (Secure Shell) access from my PC
- **Adapter 2: Internal Network (labnet)** to talk to the other lab VMs

![Adapter 1 - NAT](02a-vm-network-adapters.png)

![Adapter 2 - labnet](02b-vm-network-adapters.png)

**Disk:** 60 GB, dynamically allocated

![60 GB disk](03-vm-disk-60gb.png)

## Part 2: Installing and Checking Ubuntu

During the Ubuntu Server install I:
- Gave the labnet adapter (enp0s8) a **static IP of 192.168.10.30** with **no gateway**, so internet traffic still goes out through the NAT adapter
- **Expanded the LVM (Logical Volume Manager) root volume** to use the full disk. Ubuntu's default only uses about half the disk, which caused problems in my first attempt (see Troubleshooting).

Before installing Wazuh, I confirmed the IP address, disk space, memory, and CPU count:

```
hostname
```
```
ip a
```
```
df -h /
```
```
free -h
```

![Server IP and resources](04-server-ip-and-resources.png)

Then I tested connectivity to CLIENT01 and to the Wazuh package server:

```
ping -c 3 192.168.10.20
```
```
ping -c 3 packages.wazuh.com
```

![Ping tests](05-ping-tests.png)

I updated Ubuntu and took a VirtualBox snapshot named **pre-Wazuh**, so I could roll back if the install failed. After Wazuh was installed, I took a second snapshot named **Wazuh-installed**.

![Snapshots](06-snapshots.png)

## Part 3: Installing Wazuh

I used the Wazuh installation assistant with the `-a` (all-in-one) option, which installs the Wazuh indexer, Wazuh server, and Wazuh dashboard on the same machine:

```
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
```
```
sudo bash ./wazuh-install.sh -a
```

The install finished with **zero errors**.

![Wazuh install summary](07-wazuh-install-summary.png)

After the install, I disabled the Wazuh package repository so a normal system update can't accidentally upgrade Wazuh and break the lab:

```
sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
```
```
sudo apt update
```

Then I confirmed all three Wazuh services were **active (running)**:

```
sudo systemctl status wazuh-indexer --no-pager
```
```
sudo systemctl status wazuh-manager --no-pager
```
```
sudo systemctl status wazuh-dashboard --no-pager
```

![Wazuh services running](08-wazuh-services-running.png)

## Part 4: Accessing the Dashboard

My host PC can't reach the labnet network, so I logged into the dashboard from **CLIENT01** at `https://192.168.10.30`. The browser showed a certificate warning because Wazuh uses a self-signed certificate, which is expected in a lab.

Right away, the dashboard showed low and medium alerts. These came from the Wazuh server monitoring its own Ubuntu logs.

![Dashboard overview](09-dashboard-overview.png)

## Part 5: Deploying the Wazuh Agent on CLIENT01

Using **Deploy new agent** in the dashboard, I chose the Windows MSI (Microsoft Installer) package, set the server address to 192.168.10.30, and named the agent CLIENT01. I ran the generated install command in an admin PowerShell window on CLIENT01:

![Agent install in PowerShell](11-agent-install-powershell.png)

Then I started the agent service and confirmed it was running:

```
NET START Wazuh
```
```
Get-Service Wazuh
```

![Agent service started](12-agent-service-started.png)

CLIENT01 appeared in the dashboard as **agent 001**, status **active**.

![Agent active in dashboard](13-agent-active-dashboard.png)

## Part 6: Detection Test - Failed Logons

To test detection, I locked CLIENT01 and entered the wrong password **twice**. I stopped at two because CLIENT01 has an account lockout policy that locks the account after 3 failed attempts.

Each failed logon creates **Windows Event ID 4625**. In **Threat Hunting**, I searched for:

```
data.win.system.eventID:4625
```

Wazuh caught both attempts with rule **60122, "Logon Failure - Unknown user or bad password"** (level 5).

![Failed logon alerts](14-failed-logon-alerts.png)

The alert details show the agent name, event ID, target username, and rule information. This is the information a SOC (Security Operations Center) analyst would use to investigate a possible brute-force attempt.

![Failed logon details](15-failed-logon-details.png)

**Why it matters:** One failed logon is usually just a typo. A burst of 4625 events on one account, or across many accounts, can mean someone is guessing passwords. Wazuh also maps this rule to compliance standards such as PCI DSS (Payment Card Industry Data Security Standard), HIPAA (Health Insurance Portability and Accountability Act), and NIST (National Institute of Standards and Technology) 800-53, and to the MITRE ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge) framework.

---

## Troubleshooting

### Issue 1: First install failed - Wazuh indexer would not start

My first Wazuh server VM had **4 GB RAM, 2 CPUs, and a 30 GB disk**. Ubuntu's default LVM setup only gave the root volume about 14 GB, so the disk filled up during the install. After expanding the volume to 28 GB and trying again, the Wazuh indexer still failed to start. The log showed a CPU **soft lockup**, and the installer rolled itself back.

![Indexer failure on first attempt](00-troubleshooting-indexer-failure.png)

**Root cause:** The VM was below Wazuh's recommended hardware (4 CPUs, 8 GB RAM, 50 GB storage). The Wazuh indexer is memory-heavy and could not start with those resources.

**Fix:** I rebuilt the server from scratch with 8 GB RAM, 4 CPUs, and a 60 GB disk, and expanded the LVM volume to the full disk during the Ubuntu install. I also checked the resources *before* installing Wazuh and took a snapshot first. The second install finished with zero errors.

### Issue 2: IP address conflict

My first server was given 192.168.10.20, which was already used by CLIENT01. On the rebuild I used **192.168.10.30**.

### Issue 3: Alert timestamps 2 hours off

The failed logon alerts first showed a time 2 hours earlier than when I actually did the test (screenshot 14 was taken before the fix). The Wazuh server's clock was correct (UTC (Coordinated Universal Time), synced to internet time). The problem was CLIENT01: Windows defaults to **Pacific Time**, while my lab runs on Central Time. I set CLIENT01's time zone to Central and corrected its clock so event times line up across hosts.

```
tzutil /s "Central Standard Time"
```

Accurate time matters in a SOC, because analysts build timelines by lining up events from different machines.

---

## Skills Demonstrated

- Deploying and configuring a SIEM (Wazuh indexer, server, and dashboard)
- Linux server administration: static IP setup, LVM disk expansion, service management with systemctl
- VirtualBox networking (NAT, internal networks, port forwarding) and snapshots
- Deploying an endpoint agent on Windows with PowerShell
- Detecting failed logons (Windows Event ID 4625) and investigating alerts in Threat Hunting
- Troubleshooting: finding root causes for a failed install, an IP conflict, and a time zone mismatch

## What I Learned

- Checking hardware requirements and supported operating systems **before** deploying saves hours of troubleshooting. I chose Ubuntu 24.04 over 26.04 because Wazuh 4.14 officially supports 24.04.
- Snapshots before major changes make it easy to recover from a failed install.
- Ubuntu's default disk layout doesn't always use the whole disk, so check it with `df -h`.
- Consistent time zones across hosts matter when reading alerts and building an incident timeline.

## Next Steps

- Deploy a Wazuh agent on **DomainController01**
- Test an account lockout (Windows Event ID 4740) with a test user
- Explore other Wazuh features, such as file integrity monitoring and vulnerability detection
