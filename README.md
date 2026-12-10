# Wazuh SIEM Home Lab: Deployment and Endpoint Monitoring

- **This project demonstrates the deployment of a Security Information and Event Management (SIEM) solution using Wazuh for centralized security monitoring, log management, threat detection, and endpoint visibility**
## 🎯 Project Overview

![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-/blob/a817d5a1d3ccc1e688f3a5dc4f802b563801302e/imgs/wazuh-login.png)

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
 
 - Verify Network Configuration - 
 Check the assigned IP address  : _ip a_
 ![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/0845da489b8ad09701fd603b0670081b8ee218b3/imgs/ip%20addrr.png)
 - Install curl - The Wazuh installation requires curl  - _sudo apt install curl_
 
 - Download the Wazuh Installation Script and Install Wazuh  - curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
 - 
  Note : _A detailed guide on how to run and install Wazuh is on their official website - https://wazuh.com/install/_
   
The installer automatically deployed: Wazuh Manager, Wazuh Indexer, Wazuh Dashboard, Filebeat, TLS Certificates

![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/0845da489b8ad09701fd603b0670081b8ee218b3/imgs/no%20curl.png)

![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/0845da489b8ad09701fd603b0670081b8ee218b3/imgs/install-done.png)

![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/0845da489b8ad09701fd603b0670081b8ee218b3/imgs/install-done1.png)

- Verify that Services are installed and running - systemctl status wazuh-manager, systemctl status wazuh-indexer, systemctl status wazuh-dashboard

# Part 3: Accessing Wazuh Dashboard
- Accessing the dashboard - Wazuh Manager Dashboard can be accessing using (https://<wazuh-dashboard-ip>:443) in your preferred browser and login using the details showed in the terminal. And in this case the ip is 192.168.17.130
  
- Initial Dashboard View
- The figure below shows Wazuh dashboard immediately after installation before adding any endpoints 
![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/f3ccd28a07e008bcb76dade0fa0fdb5389b36be8/imgs/dash-vm.png)

- The figure below shows a view of the initial Wazuh dashboard immediately after installation before adding any endpoints from the guest OS (Windows)
![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/f3ccd28a07e008bcb76dade0fa0fdb5389b36be8/imgs/dash-guestOS.png)

# Part 4 : Deploying a Linux Endpoint
Objective - Add a Kali Linux endpoint into Wazuh for security monitoring.
  ## Verify Connectivity 
- Switch to root:  _sudo i_
- Ping the Wazuh Manager: _ping 192.168.17.130_  - the successful replies verifies network communication.

![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/a4de2e7f793377b61c73d6c3cf89dee0738bc173/imgs/deploy-agent-linux2.png)
 _this images shows that KaliLinux VM running in Oracle VirtualBox can successfully communicate with Wazuh SIEM Server/Manager installed in UbuntuVm in Vmware workstation_

  ## Configure the Agent Deployment
  1. From the Wazuh Dashboard, navigate to Endpoints → Deploy New Agent
  ![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/c0050df0ab5dcc4e1f8b06168620c6ca66018e3b/imgs/deploy-agent-linux1.png)
  2. For the installation package, choose Linux (DEB amd64)
  3. Enter Server Address: 192.168.17.130, Agent Name: Linux_Host, Group: Default
  4. Here we are set now. Copy the generated commands and paste them into your KaliLinux terminal then hit enter to install the agent.
  ![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/c0050df0ab5dcc4e1f8b06168620c6ca66018e3b/imgs/deploy-agent-linux3.png)

  5. Kali Linux Wazuh Agent successfully downloaded and installed
  6. Start the Agent in the terminal 
         _- sudo systemctl daemon-reload
         - sudo systemctl enable wazuh-agent
         - sudo systemctl start wazuh-agent
         - systemctl status wazuh-agent_
 ![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/c0050df0ab5dcc4e1f8b06168620c6ca66018e3b/imgs/deploy-agent-linux-done.png)

  - KaliLinux Endpoint is now successfully deployed and is accessible from the Wazuh SIEM Manager as shown below 
 ![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/c0050df0ab5dcc4e1f8b06168620c6ca66018e3b/imgs/deploy-agent-linux-done1.png)
  
## Part 5 : Deploying a Windows Endpoint
  Objective - Enroll a Windows 11 endpoint into Wazuh.
  
1. Verify Connectivity - Open PowerShell as Administrator:
    - _ping 192.168.17.130_
    
2. Deploy Agent - 
   -  Navigate to: Endpoints → Deploy New Agent
   -   For the installation package, choose Windows
   -  Enter Server Address: 192.168.17.130, Agent Name: Linux_Host, Group: Default
  ![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/25823fc335b617959b496ab1bab648468d23b29d/imgs/deploy-agent-win.png)
   - Install the generated Wazuh Agent package by running the generated commands in powershell  
![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/09fc6a0e87ee890041176b58086e22ca6962b37b/imgs/deploy-agent-win1.png)
![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/09fc6a0e87ee890041176b58086e22ca6962b37b/imgs/deploy-agent-win2.png)

   - Verify Service - _Get-Service wazuh_
   - Start the Service (Wazuh) - _NET START Wazuh_
   
![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/09fc6a0e87ee890041176b58086e22ca6962b37b/imgs/win-agent-start.png)

   - Windows Endpoint is now successfully deployed and is accessible from the Wazuh SIEM Manager as shown below 
![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/09fc6a0e87ee890041176b58086e22ca6962b37b/imgs/win-agent-start1.png)

## Part 6: Endpoint Registration Verification

After enrolling both endpoints, the Wazuh dashboard displayed both agents successfully. 
_Both Windows and Kali Linux endpoints reporting successfully as shown below_
![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/09fc6a0e87ee890041176b58086e22ca6962b37b/imgs/Ubu-agents-2.png)

Results : ✅ Both agents registered   ✅ Both endpoints online  ✅ Event collection operational  ✅ Centralized monitoring established

## Part 7: Endpoint Asset Inventory
 - Wazuh automatically gathers host information from enrolled systems.
 - In the Wazuh Dashboard, navigate to: Endpoints → Linux_Host
 
 _The snapshot below shows asset inventory and endpoint monitoring details collected from Kali Linux._
 ![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/061c4e920655bf0deafde6c158400e398909e6eb/imgs/Linux-Host.png)

From the Linux endpoint dashboard, a system admin or Soc Analyst can utilize the security monitoring features available like : 
   - Vulnerability Detection
   - Compliance Monitoring
   - Configuration Assessment
   - File Integrity Monitoring
   - MITRE ATT&CK Mapping
   - Security Event Monitoring

## Part 8: Threat Hunting and Log Analysis
 - Objective - Validate collection of security events from monitored assets.
 - Navigate to: Threat Hunting → Events
   
_The snapshot below shows Security event data collected and displayed through the Threat Hunting module._
 ![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/061c4e920655bf0deafde6c158400e398909e6eb/imgs/threat-hunting-logs.png)

 ## 🎯IT Hygiene Assessment
 Summary - The Wazuh deployment successfully established centralized visibility across Linux and Windows systems.
 ![image](https://github.com/FRANCOJUMAH/Wazuh-SIEM-Lab/blob/061c4e920655bf0deafde6c158400e398909e6eb/imgs/hygiene%20report.png)
 
    Infrastructure Status
**Component Status**
  - Ubuntu Wazuh Manager  ✅ Operational
  - Wazuh Dashboard	✅ Operational
  - Kali Linux Agent	✅ Connected
  - Windows Agent	✅ Connected
  - Threat Hunting	✅ Functional
  - Endpoint Inventory	✅ Functional
  - Log Collection	✅ Active

**🎯Findings**
  - Endpoint Monitoring
  - All enrolled agents remained online.
  - Endpoints reported health and inventory information successfully.
  - Log collection was functioning correctly.
    
**Next task on this lab is :**
 - Enable Security Configuration Assessment (SCA) scans.
 - Configure File Integrity Monitoring (FIM) on critical paths.
 - Integrate firewall Syslog events.
 - Configure Active Response actions.
 - Enable email notifications for high-severity alerts.
 - Create custom detection rules based on organizational requirements.

**🎯Resources**
- Wazuh - https://documentation.wazuh.com/current/getting-started/index.html
- Vmware Workstation - https://www.vmware.com/info/workstation-pro/evaluation
- Virtual Box - https://www.virtualbox.org/wiki/Downloads
- Ubuntu - https://ubuntu.com/download/desktop
- Video of this lab showing Wazuh SIEM - https://lnkd.in/p/dYrAQZNg


  _N/B - This is not the end. There are so many functionalities to unwind in this lab. 
  I hope this doc was instrumental and of help as you go on to set up your lab environment that would go along to help in learning and monitoring your network environments_
  
   _Credits >> Franco Juma, Follow and connect with me on LinkedIn : https://www.linkedin.com/in/franco-jumah/_
    
                                                          Keep Building and Keep Learning
  
              
