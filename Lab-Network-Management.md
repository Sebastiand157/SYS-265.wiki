# Lab Network Management

*Disclaimer - The following content was taken from the class SYS265*

In this lab, we are going to configure SNMP services on fw01, web01 and ad01.  We are going to configure a network monitoring system called nmon01, where we will query our systems for SNMP properties.

### Prerequisites
* Set up web01: 10.0.5.200/24; web01-Name; does not join AD; everything else
* AD is happy, & DNS Names are resolving
### Configure fw01's SNMP Service
* Figure out how to enable SNMP services on pfSense.  Fill out the SNMP Daemon settings, and pay attention to the community string.  Make sure to Bind SNMP to the LAN interface. Use your name for the System Contact. 

### Steps I took

- Connect to the lan in the settings of Vcenter
- added a user (seb)
- gave my user a password
- made my user an administrator
- changed the host name
- configured the ip address 
- added web01 to the DNS manager

### Hint: Most of these requirements above can be done with nmtui

### Enable the SNMP service

- For this I just went to my wks box and went to pfsense
- After I signed in I just went to the wizard settings
- I enabled the SNMP service, and then made sure to save and restart the service

### Configure nmon01

- 10.0.5.11/24, DNS’s IP, add domain to the search suffix in network, hostname, nmon01-yourname, records, sudo named user, disable root SSH, and manage with your sudo account via PuTTY or Powershell/SSH from mgmt01 (FYI: last reminder)

- Esstentially did the exact same steps for web, but obviously gave it a different IP address and hostname

- Ran the command: (sudo yum install net-snmp-utils) on nmon01
- Next I ran (sudo yum install net-snmp-utils net-snmp)

The default snmp configuration does not suit our purpose. Make a backup copy of /etc/snmp/snmpd.conf and create a new/blank version.

Edit your new snmpd.conf to reflect the following contents (these should be the only four lines in the file)

![sbby](https://github.com/user-attachments/assets/1507da6a-dcfa-49a1-9455-4db69d73b251)

- enable and start the snmpd service
- check the status of the snmpd service and debug any errors
- allow port 161/udp or the snmp service through the firewall permanently
- From nmon01, query web01

### Install SNMP Service on AD01
Figure out how to install the SNMP Service Feature on AD01 using Server Manager on MGMT

- I completed this by going to add roles and features
- Then going through the installation steps, and when I got to features, I checked off SNMP service

### Install SNMP Tools on MGMT01
Figure out how to install the SNMP-Tools Remote Administration Feature on MGM01

- I did the exact same thing for MGMT, but instead I added feature administration tools instead of SNMP service.

Enable Remote Management on AD01

Remote Computer Management does not work immediately for our remote AD01 Server due to firewall restrictions as seen in the error message.

![s111](https://github.com/user-attachments/assets/d42e7fb4-1244-4ecf-9b1e-a5f263c75d78)

### Notes to self:

This is an expected error, so DON'T freak out if you see this.

Change the firewall rules by enabling the "Remote Event Log Management" Firewall group.

![fixer](https://github.com/user-attachments/assets/7a4834bf-47ce-4107-8dd8-0d8457f217bf)

This image above shows the command you need to run to fix this issue and it will be fixed.

### Steps I took

- I went to the computer manager
- Then I went to services and applications
- Services
- SNMP servers
- Under the name section, I went to SNMP servers and went to properties
- I went to security
- Add
- SYS265
- Check off "Accept SNMP Packets from nmon01-seb
- Lastly restart the service

After everything is all said and done you should be able to access this page:

![saved](https://github.com/user-attachments/assets/37725d56-b962-485f-9be8-77017e1e0ffc)

Adjust the SNMP service properties on AD01 to add the SYS265 community string and limit queries to those from nmon01.
 
- Restart the SNMP Service on ad01

### Query AD01 from nmon01

- From nmon01, find out how much snmp information is available.  In this case, 11843 lines were returned from the SNMP query to ad01.

![brox](https://github.com/user-attachments/assets/88125ade-eec8-4d02-9ead-eda28794380b)

## Deliverables

- From this point on it is essentially the deliverables which I either completed in these steps, or I simply have to run commands which should work if all previous steps are right.

### Deliverable 1

Deliverable 1.  Take a screenshot of the output that shows some of the SNMP values from fw01 (note the nslookup to make sure of the hostname).  

![Lab1D1](https://github.com/user-attachments/assets/48a750ab-0f64-4e7b-ae36-b2410aa97f28)


### Deliverable 2

Deliverable 2.  Provide the output from the following command run on nmon01.

![Lab1D2](https://github.com/user-attachments/assets/15c4418a-cee5-4e85-8370-21cd5c521df1)

### Deliverable 3

Deliverable 3.  Provide the output of the SNMP system values on ad01 with the following command

![Lab1D3](https://github.com/user-attachments/assets/6124fa25-55cc-4287-8eb5-b8c967eecdf7)


### Deliverable 4

Deliverable 4.  Provide a screenshot from the tcpdump session on web01 that shows the clear text community string.  Remember, anyone in a position to grab packets between nmon01 and the target can see this string.

![Lab1D4](https://github.com/user-attachments/assets/f32802d2-2083-48ef-b374-c4f9dec46a96)


### Deliverable 5

Deliverable 5:  Tech Journal entry - This week’s journal should include notes re: SNMP 

- SNMP Walk: An SNMP walk is a process that uses the SNMP (Simple Network Management Protocol) to gather information from devices on a network. It can be used to troubleshoot issues with networking devices. The way it works is that it uses a SNMP GETNEXT request to query devices for information. It can also be used to monitor device health and performance, and also confirm SNMP communication with remote devices.

- TCP DUMP: A TCP Dump is a command-line packet analyzer that captures and inspects network traffic in real-time. It allows users to filter packets based on protocols, source/destination IPs, ports, and other parameters for detailed network analysis. Network administrators and security professionals use it for troubleshooting, monitoring, and detecting suspicious activity. The captured data can be displayed live or saved in a file for later examination with tools like Wireshark.

- SNMP tools: SNMP (Simple Network Management Protocol) tools are utilities used to monitor and manage network devices like routers, switches, and servers. They collect data on performance, availability, and faults by querying SNMP-enabled devices for metrics such as CPU usage, bandwidth, and uptime. Administrators use SNMP tools for network monitoring, alerting, and troubleshooting to ensure optimal performance. Popular SNMP tools include SolarWinds, PRTG Network Monitor, and OpenNMS.

