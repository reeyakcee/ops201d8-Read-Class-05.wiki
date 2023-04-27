**Windows Command Line Tools**
**Below you will find some reading material, code samples, and some additional resources that support today’s topic and the upcoming lecture.**

**Review the Submission Instructions for guidance on completing and submitting this assignment.**

**Reading**

This topic is important as Command line utilities will be used during both normal operation and while troubleshooting a Windows computer.

This topic is important as it allows computer to talk to each other. SMB is a network file sharing protocol that requires an open port on a computer or server to communicate with other systems.

****Windows troubleshooting command lines are:****
a) chkdsk.exe - Check disk 
b) regedit.exe -Registry Editor
c) sfc.exe - system file checker 
d)taskmgr.exe - Task Manager
e)tasklist.exe- Task List 

****Windows Network Troubleshooting Utilties:****
**ipconfig**: Display basic TCP/IP configuration, such as IP address, subnet mask, and
default gateway.
 **ipconfig /all**: Display TCP/IP settings, including your Media Access Control (MAC)
address, domain name system (DNS) server, and lease information.
** ipconfig /release**: Release your IP address.
** ipconfig /renew**: Renew your IP address.
 ping <IP address> or ping <host name>: Send four test messages to the IP address or
host name you specify; verify whether the other system is up and running.
 **netsta**t: Display TCP/IP protocol statistics and connection information. Can be used to
see who is connected to your system; what ports are open; and if you use an -o switch,
what the process ID is of the program that opened the port.
 **nbtstat**: Troubleshoot NetBIOS over TCP/IP. For example, you can view a remote
NetBIOS name table using nbtstat -a <IP address>.
 **nslookup**: Troubleshoot DNS problems. For example, you can get a listing of all the
records in DNS using nslookup.
** arp**: Troubleshoot ARP. For example, you can use arp -a to view your Address Resolution
Protocol (ARP) cache.
 **Tasklist**: View a list of running processes.

The Server Message Block Protocol (SMB Protocol) is a client-server communication protocol used for sharing access to files, printers, serial ports, and data on a network. It can also carry transaction protocols for authenticated inter-process communication.

SMB works through a client-server approach, where a client makes specific requests and the server responds accordingly. This is known as a response-request protocol. This protocol facilitates file shares between networked computers.

**How does SMB protocol work?**
Once connected, it enables users or applications to make requests to a file server and access resources like printer sharing, mail slots, and named pipes on the remote server. This means a user of the application can open, read, move, create, and update files on the remote server.

**There are two ports 139 and 445**

Port 139 is used by SMB dialects that communicate over NetBIOS. It operates as an application layer network protocol for device communication in Windows operating systems over a network. For example, printers and serials ports communicate via Port 139.

Port 445 is used by newer versions of SMB (after Windows 2000) on top of a TCP stack, allowing SMB to communicate over the Internet. This also means you can use IP addresses in order to use SMB like file sharing.

Open ports are necessary to communicate across the Internet. However, an open port can become a security risk when the service listening to the port is misconfigured, unpatched, vulnerable to exploits, or has poor network security rules. An open port can be checked  using the netstat command.

**How do we keep port 139 and 445 secure?**
a) Ports 135-139 and 445 are not safe to publicly expose.
b) Keep your systems up-to-date to avoid exploits of known vulnerabilities and cyberattacks.
c) Always backup the data and put it securely.
d) Using Firewalls.
e) Use VPN to protect network traffic.
f) Using MAC address filtering to prevent unknown access to your network.

UpGuard protects business from data breaches, identifies  all of data leak and helps  continuously monitor the security posture.

Things I want to know is there are lot of things that I don't know. I am looking to go further study and learn how to apply it. 

****CITATION****
https://www.professormesser.com/free-a-plus-training/220-1002/microsoft-command-line-tools/

https://gcit.enschool.org/ourpages/auto/2017/8/2/56105037/220%20901%20Cheat%20Sheet%202017.pdf

https://www.upguard.com/blog/smb-port






