# Wazuh SIEM Home Lab: Deployment and Endpoint Monitoring


## 🎯 Project Overview

![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-/blob/a817d5a1d3ccc1e688f3a5dc4f802b563801302e/imgs/wazuh-login.png)

- **This project demonstrates the deployment of a Security Information and Event Management (SIEM) solution using Wazuh for centralized security monitoring, log management, threat detection, and endpoint visibility**
- The lab environment was built using virtualization technologies and consists of:
     - Ubuntu Desktop hosting the Wazuh Manager
     - VMware Workstation as the primary hypervisor
     - Kali Linux VM monitored through a Wazuh Agent
     - Windows 11 Host Machine monitored through a Wazuh Agent

The objective was to deploy a fully functional Wazuh SIEM platform, onboard multiple endpoints, collect security events, perform threat hunting, and review endpoint security posture through Wazuh's built-in security modules.

# 🎯 Objectives
  - Deploy Ubuntu in VMware Workstation
  - Install and configure Wazuh Manager
  - Access and verify the Wazuh Dashboard
  - Onboard Linux and Windows endpoints
  - Collect and monitor system events
  - Perform threat hunting and event analysis
  - Review endpoint inventory and compliance visibility
  - Generate Reports i.e IT Hygiene assessment
    
🛠️ Technologies Used : Wazuh SIEM 4.14.11, Ubuntu Desktop, VMware Workstation, Oracle VirtualBox, Kali Linux 2023.3
Windows 11 Pro, Linux CLI, PowerShell, Syslog, Endpoint Security Monitoring

# 🏗️ Lab Architecture
                               ┌─────────────────────┐
                               │   Wazuh Dashboard   │
                               │   192.168.17.130    │
                               └──────────┬──────────┘
                                          │
                                          │
                               ┌──────────▼──────────┐
                               │    Wazuh Manager    │
                               │    Ubuntu Desktop   │
                               │ VMware Workstation  │
                               └──────────┬──────────┘
                                          │
                  ┌───────────────────────┼───────────────────────┐
                  │                                               │
                  │                                               │

         ┌────────▼────────┐                          ┌───────────▼──────────┐
         │ Kali Linux VM   │                          │ Windows 11 Host      │
         │ Oracle VBox     │                          │ Physical Machine      │
         │ Wazuh Agent     │                          │ Wazuh Agent           │
         └─────────────────┘                          └───────────────────────┘


# Part 1: Ubuntu Environment Preparation
Objective - Prepared an Ubuntu virtual machine to host the Wazuh SIEM platform. This Ubuntu VM in this lab acts as the Wazuh Server hosting the SiEM.

Activities:
  - Created Ubuntu Desktop VM in VMware Workstation
  - Configured networking
  - Updated system packages
  - Installed required dependencies

Ubuntu Desktop Virtual Environment ready as shown in the figure below 
![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-/blob/a817d5a1d3ccc1e688f3a5dc4f802b563801302e/imgs/Install-ubuntu.png)

![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/bc219256922c11e1cfae6a1229918acbcedfbf34/imgs/Ubu-ready.png)

# Part 2: Installing Wazuh SIEM
Objective - Deploy the Wazuh Manager, Indexer, and Dashboard
 - Run the terminal with root privileges  - _sudo bash_ 
 
 - Verify Network Configuration
 Check the assigned IP address  : _ip a_
 ![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/0845da489b8ad09701fd603b0670081b8ee218b3/imgs/ip%20addrr.png)
 - Install curl - The Wazuh installation requires curl  - _sudo apt install curl_
 
 - Download the Wazuh Installation Script and Install Wazuh  - curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
   _A detailed guide on how to run and install Wazuh is on their official website - https://wazuh.com/install/
   
The installer automatically deployed: Wazuh Manager, Wazuh Indexer, Wazuh Dashboard, Filebeat, TLS Certificates

![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/0845da489b8ad09701fd603b0670081b8ee218b3/imgs/no%20curl.png)

![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/0845da489b8ad09701fd603b0670081b8ee218b3/imgs/install-done.png)

![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/0845da489b8ad09701fd603b0670081b8ee218b3/imgs/install-done1.png)

## 📝 Background check

1. Environment Setup
- Host Machine: Vmware Worksatation running Ubuntu
- Host Machine : Windows 11 running as a Guest OS
- Host Machine: Oracle VirtualBox running Kali Linux VM

- Networking: Two subnets, one virtual network - 192.168.17.0/24 and a logical network 192.168.1.0/24)

Requirements:

- ManageEngine OpManager installer (.bin file)
  Here you can get the installation files for different platforms - https://www.manageengine.com/download.html

- Root or sudo privileges

- Working network connectivity between VM and monitored subnets
 
_Kali Linux - Linux is running as a virtual machine as shown below_
  ![image](https://github.com/FRANCOJUMAH/Network-Monitoring/blob/810389816d1be622b00d06af49e4d3fa957af3e6/imgs/Kali-Linux.jpg)
  
_Manage Engine Installer bin file in the default downloads folder_
  ![image](https://github.com/FRANCOJUMAH/Network-Monitoring/blob/810389816d1be622b00d06af49e4d3fa957af3e6/imgs/bin%20install.jpg)
 








