# Lab00 - Routing and Windows
*Disclaimer: The following content is taken from the class SYS-265 Administered by Champlain College*

Prerequisites: SYS-255

### Before starting take a snapshot of every single VM!

This lab will rely on some of the skills you have already learned in Systems Administration 1 and Network Protocols.  You will build a simple network that will serve as the foundation for future labs.  It is important that you make this a reliable build that you have total familiarity with because subsequent activities will use this architecture as a point of departure.

## Requirements

### FW01
Firewall is a pfSense router + firewall + gateway that you will need to configure in order to route traffic between your private network and your public network. As in SYS-255, FW has two network interfaces.  
You will have your unique public IP address assigned via on the Canvas home page.
(My IP for this class is 10.0.17.102)

<img width="930" height="834" alt="demo1" src="https://github.com/user-attachments/assets/b2db5165-0ebb-4889-8eed-472e526e9c3d" />


### Virtual Networking
The following screenshot below shows the appropriate virtual network configuration for fw01. 
Notes: (PLEASE MAKE SURE YOU DO THIS, AND THEN SNAPSHOT BEFORE STARTING!)

<img width="623" height="208" alt="image" src="https://github.com/user-attachments/assets/68a5a65a-89bf-4929-8d16-d2cc53ef9886" />


## Default passwords
* Rocky VM:  root/Ch@mpl@1n!25
* Ubuntu VM:  ubuntu/Ch@mpl@1n!25
* pfsense: admin/pfsense


## Steps:

Power on your fw01 VM and Open a VM Console
Find the menu items or icons that allow you to first power on, and then open a web console to your firewall virtual machine.
This is what it will look like below:

<img width="621" height="407" alt="demo3" src="https://github.com/user-attachments/assets/e8c41a6c-f821-4914-93ab-326a3fd37146" />

Step 1: Assign Interfaces
Our interfaces should be assigned in the same order as they appeared in our VMWare configuration, namely the WAN should be associated with the first interface and the LAN should be associated with the second interface. 

To double check & match network interface addresses, first find out the MAC addresses of the FW01’s network interfaces:  
### 1. Select 1 to reassign Network Interfaces and follow the following steps:

For due diligence, double check the MAC addresses to match what vSphere displays above. In this example, we cabled the WAN network adapter on 00:50:56:B3:65:C0 in vSphere, which matches em0 in PfSense. This is good as it means we cabled it correctly and PfSense sees the Network Adapter we want to use for WAN connectivity. The similar principle of matching MAC addresses applies to the LAN network adapter and its MAC address displaying in PfSense for em1. If these MAC addresses do not match, then effectively you have miscabled the VM, and thus no network connectivity until that is resolved.
2. Do not configure VLANs now
3. The WAN interface name should be changed to em0
4. The LAN interface name should be changed to em1
5. If prompted for an optional interface, just select <ENTER>
If successful, your interfaces should look like this:
When prompted to proceed, do so.
### Step 2: Set interface IP address
The first interface em0 will be assigned to an WAN address that is documented in the course Network Assignments in Canvas. This interface represents the outside of your network.  Make sure to use your assigned IP address instead of the instructor IP address shown in the following screenshots.
1. Select 2 to Set interface IP Address
2. Select 1 again to pick the WAN interface
3. Do not use DHCP for the WAN IPv4 address
You are using a 24 bit subnet mask
4. For the WAN, your upstream gateway is 10.0.17.2
Use the gateway as your IPv4 name server as well
5. We will not be using IPv6, respond no when asked about DHCP.
6. Press <ENTER> to bypass IPv6 configuration
7. When asked about HTTP for the GUI, respond no (we want to use secure https)
### Part Two of setting IPS
1. Select 2 again to configure the other Interface's IP Address
2. Select 2 to pick the LAN interface
3. We are not using DHCP
4. Your LAN IP Address is 10.0.5.2.  This is the same for every student.
5. You are using a 24 bit subnet mask
6. You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
7. No DHCP
8. Press <ENTER> to bypass IPv6 configuration
9. Do not enable a LAN DHCP Server
10. Do not revert to HTTP
If you have followed all the steps correctly it should look similar to this:

<img width="620" height="406" alt="demo4" src="https://github.com/user-attachments/assets/e3d8cc65-af09-4803-a63b-6ad1ff5d1973" />


### FW01 done (for now) WKS01 time :)

Figure out how to adjust wks01's VMWare Network Configuration such that it is on your LAN segment (see above for reference 'second picture') 0:

### Your hostname/computer name should be set to wks01-yourfirstname.

1. Open File Explorer
2. Right-Click on “This PC”
3. Click “Properties
4. If you aren’t on the ‘System Tab’ already then navigate to it
5. Select the ‘Rename this PC’ option
6. Change it to wks01-yourfirstname


The Windows 11 desktop system (wks01) will display the champuser username which uses its default password (in Canvas). You will need to set up a new local administrator account, which you will use for the rest of the term.
Here are [specific instructions](https://docs.google.com/document/d/1mnjUIZ1UqK6Klw2ZKlOs8Gf7nMETFqud6lb-eIyD2HE/edit?usp=sharing) on how to add a new local administrative user.

Proof the local admin account is working:

![image](https://github.com/user-attachments/assets/3166e982-5db5-4081-95b5-6edd792cee95)


![image](https://github.com/user-attachments/assets/03b973aa-e5c7-4d54-96e1-c0fda402d304)


Make sure you have the following network configuration items taken care of following installation:

![image](https://github.com/user-attachments/assets/6b1a5235-e352-42ca-97a6-e418bfcedeb1)

### fw01 gui configuration
You may have noticed that your Windows 11 system is not connected to the internet, so we will need to adjust our firewall (fw01) to make this happen.  Navigate to fw01's IP LAN IP address (bypass any certificate warning).

Note: If you are not able to access this page then you have an issue that you must go back and check for

The page should look like this:

![image](https://github.com/user-attachments/assets/6665fdd1-0f0b-48d1-9441-29d02fcf6f50)


Login information provided above in the beginning of this page

### Go through the setup wizard and make the following changes:
1. System Wizard: General Information
2. Hostname: fw1-yourfirstname
3. Domain: yourfirstname.local
4. Primary DNS: 8.8.8.8
5. System Wizard:  Configure WAN Interface
6. RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
7. System / User Manager:  Set Root Password (Up to you. If you set it, then you need to remember it!)

Should look like this:

![image](https://github.com/user-attachments/assets/fde4b903-3a40-4501-a8fb-3800ad1baab8)

### You should now have internet access!

From here on out I did not include as many notes because I want to be able to remember the process. I still included notes for reference because I am human and can forget things. Important notes: 

## AD01 - Server Core

1. Change and record the new administrator password for the Server Core machine.
2. Using sconfig, configure the following:

Network Settings

	* IP:  10.0.5.5

	* Netmask: 255.255.255.0

	* Gateway: 10.0.5.2

	* Preferred DNS: 10.0.5.2

3. Computer Name:  ad01-yourname

Afterwards it should look like this:

![image](https://github.com/user-attachments/assets/67ad48aa-fa3f-49f7-af0b-f85508d36749)


### Installing AD on Server Core.

In previous courses, you have relied on the GUI to install AD.  This time, we will use powershell.

On AD01, invoke Powershell and use the CLI to install Active Directory and create a new Forest with a Domain Name of yourfirstname.local (not hermione.local…)

![image](https://github.com/user-attachments/assets/dec35d6b-1a76-4a66-8a7d-34a0559a946c)

Install the Forest with the following command:

![image](https://github.com/user-attachments/assets/fe25cab9-0d71-4a11-8b9d-b3e44787104d)

Read through the install prompts, and it will take some moments & of course an auto reboot.

When complete, you should be able to show that you are the Domain Admin account of yourname.local, and NOT the Local Admin Pre-AD account (this Local Admin account is suppressed on Domain Controllers, but not on Member Servers or Clients):

![image](https://github.com/user-attachments/assets/5603a022-6478-4a1d-897c-760a1155d87e)


## Configure MGMT01

MGMT01 is a Server 2019 with GUI.  Its job will be to remotely manage any server core systems.  It should be configured with Network Adapter 1 on SYS265-LAN-your.name just like the other LAN based VMs.

1. Using sconfig from command prompt, make updates manual
2. MGMT01 should have the IP address of 10.0.5.10
3. gateway of 10.0.5.2
4. DNS should be set to the IP of the new DNS server
5. Hostname should be mgmt01-firstname
6. Join it to your domain

After rebooting mgmt01, make sure you login to the domain, and not the local host.

On MGMT01, figure out how to Install the following features on mgmt01:

![image](https://github.com/user-attachments/assets/9ef37c85-b16d-4bc1-9ddc-639a86f8f393)


Using Server Manager on mgmt01, add ad01 to the list of managed servers.

### Domain Users

* Using Active Directory Users and Computers, create the following domain named users:
* first.lastname (domain named user)
* first.lastname-adm (domain named admin)
* Add your -adm account to the Domain Admins group

### DNS

* Create a Reverse Lookup Zone for the 10.0.5 network
* Create an A record and PTR record for fw01-yourname
* Manually add the PTR records for ad01 and mgmt01. Your PTR records should look similar to this:


![image](https://github.com/user-attachments/assets/da590856-a760-42aa-908e-c2685ea5a85a)

On MGMT01, logout and then re-login as your -adm@yourdomain account

### Notes: I accidentally skipped this step which gave me issues because I was not a domain admin. I made another domain admin account to fix this, and once I realized that I wasn't logged in with the original one I felt so silly. Please make sure you are running correct commands/steps on correct accounts.

Once all of this is done have WKS01 join the domain

## Deliverables:

Deliverable 1: Invoke powershell on mgmt01 and query the active directory for your three Windows computers:

![image](https://github.com/user-attachments/assets/a2bc5294-8faf-4170-9004-3cd4ae4b2ec7)

Deliverable 2: Enumerate your two named Domain Users (adjust filter for your name)

![image](https://github.com/user-attachments/assets/7339a268-112f-412d-a21f-0b59c2390948)

Deliverable 3: Print your DNS Server address and DNS A Records

![image](https://github.com/user-attachments/assets/2544b07a-9494-47c4-93eb-9ceb31b490f6)

Deliverable 4: Check the first 3 hops of your route.  Your network route should go through fw01's LAN interface(10.0.5.2) to the WAN default gateway 10.0.17.2 and then out through the CYBER.LOCAL default gateway on the 192.168.4.0/24 Network.  You can use the powershell or the traditional tracert method.  Provide a screenshot.

![image](https://github.com/user-attachments/assets/6e3019cd-dd0e-4efa-9605-d1f451d87dbb)

Deliverable 5: Deliverable 3 asked for A records.  Figure out how to enumerate all the PTR records.  Provide the command and the output PTR records.  Here's what the output should look like:

![image](https://github.com/user-attachments/assets/812ca35d-5e65-43ec-9ebd-953816eea04a)


# TroubleShooting Steps:

1. Make sure you had the correct Syntax
2. Ensure you make sure your IPs are all set correctly
3. Ensure you are on the correct account (Admin/Domain Admin)
4. If all three previous steps are correctly then make sure you know how to navigate to desginated area (use google if you need help)
5. check all previous steps to ensure they are correct
6. If you are locked out or did something you can't undo, then revert to your snapshot :(










