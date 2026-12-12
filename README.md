Home IT Support Lab: Ubuntu Linux in VirtualBox

A hands-on lab built in Oracle VirtualBox to practise core IT support skills: configuring an operating system, managing users and permissions, installing software and troubleshooting network faults.
Each task records the commands used, screenshots and the problem, diagnosis, fix and result. Snapshots were used as restore points so I could safely break things and recover.

Environment

Virtualisation: Oracle VirtualBox 7.2.x (Guest Additions 7.2.20)
Guest OS:	Ubuntu 26.04 LTS (kernel 7.0.0-44)
Resources:	4 GB RAM, 4 CPUs, 25 GB virtual disk

<img width="1564" height="935" alt="01-virtualbox-overview png" src="https://github.com/user-attachments/assets/8e66f843-18d3-4861-ada7-c75804c1064b" />

1 - Setup
<img width="2319" height="1276" alt="Screenshot 2026-11-25 224457" src="https://github.com/user-attachments/assets/9f9b953e-f0f2-4baa-8204-d0aeb7b8381c" />
Installed Ubuntu from the ISO, created a user account and updated the system with sudo apt update && sudo apt upgrade.
Installed VirtualBox Guest Additions manually from the mounted disc, then took a snapshot as a clean restore point:

sudo apt install -y build-essential dkms linux-headers-$(uname -r)
<img width="1552" height="910" alt="Screenshot 2026-11-28 203905" src="https://github.com/user-attachments/assets/db41738e-ae56-4167-b906-3c84b4d5cc36" />

sudo sh ./VBoxLinuxAdditions.run


Issues solved: the Guest Additions installer did not start automatically, so I ran it manually; a stray space in an apt command caused a syntax error; and sudo reboot was blocked by the active desktop session, 
so I restarted from the desktop instead.

<img width="1510" height="1021" alt="Screenshot 2026-11-28 204307" src="https://github.com/user-attachments/assets/4dd1b715-c2e1-41c4-8a68-365abcfa68ab" />


2 - Explore the System

uname -a    kernel and system information
df -h       disk usage
free -h     memory usage
ip a        network interfaces and IP addresses

Checked the kernel version, disk space (25 GB, 30% used), memory (3.3 GB) and network address.

Output of uname, df, free and ip a
<img width="1182" height="736" alt="Screenshot 2026-11-29 183506" src="https://github.com/user-attachments/assets/8b6cac87-69a8-4627-b4bd-9d52ff70c89f" />

3 - Users and Permissions

sudo adduser testuser
echo "Hello World!" > myfile.txt
chmod 600 myfile.txt           - restrict the file to its owner
<img width="1161" height="724" alt="Screenshot 2026-11-29 185136" src="https://github.com/user-attachments/assets/e69eb43f-7506-45f8-b9a0-230c49cfef6e" />
su - testuser
cat /home/vboxuser1/myfile.txt   - Permission denied
<img width="1135" height="722" alt="Screenshot 2026-11-29 185544" src="https://github.com/user-attachments/assets/ac37eb1b-8430-4b96-892c-525baafc3d40" />

Created a second user and restricted a file to its owner with chmod 600. The second user then received "Permission denied", confirming how Linux file permissions work.
<img width="1161" height="724" alt="Screenshot 2026-11-29 185136" src="https://github.com/user-attachments/assets/133a4f69-d43b-43fc-9317-459e09016543" />
Creating a user and changing file permissions Permission denied for the second user


4 - Software Management

sudo apt install htop
htop
sudo apt remove htop

Installed htop, used it to monitor processes and memory use, then removed it.
<img width="1144" height="701" alt="Screenshot 2026-11-29 185931" src="https://github.com/user-attachments/assets/26b29c76-6726-4735-b6bd-4f2816ff31e1" />
htop showing running processes Removing htop with apt


5 - Break It and Fix It

For each fault I followed the same method: identify the problem, find the likely cause, test it, apply a fix, verify the fix and document it.

Scenario A: Network connection disabled
<img width="1158" height="714" alt="Screenshot 2026-11-30 214357" src="https://github.com/user-attachments/assets/c0c8672e-5fd2-4ef5-a3b8-111dc1af53ec" />

Problem: the VM had no network connection.
Diagnosis: ip a showed the network interface (enp0s3) with no IP address assigned.
<img width="1167" height="718" alt="Screenshot 2026-11-30 214507" src="https://github.com/user-attachments/assets/8039edf9-7bef-495d-9f9e-a1e819b2d59f" />
Fix: turned the wired connection back on in Settings, Network.

Wired connection disabled in Network settings ip a showing no IP address Connection restored
<img width="1177" height="722" alt="Screenshot 2026-11-30 215027" src="https://github.com/user-attachments/assets/6ead7ff7-e0ec-44c7-b4ce-595322dec0b8" />


Scenario B: DNS fault

Problem: websites could not be reached by name even though the VM appeared connected.
Diagnosis:

ping 8.8.8.8         works: 0% packet loss, so the connection is fine
ping bbc.co.uk       fails: "Temporary failure in name resolution"
nslookup bbc.co.uk   times out against the local resolver
resolvectl status    shows the DNS server is set to 1.2.3.4

An IP address responded but a name did not, so the fault was DNS, and resolvectl status showed the cause: an invalid DNS server (1.2.3.4). 
IPv6 was disabled for the test so it could not supply a working DNS server.

Fix: set DNS back to Automatic, re-enabled IPv6 and reconnected.
Result: ping bbc.co.uk and nslookup bbc.co.uk worked again.

IP ping works but name lookup fails resolvectl status showing the invalid DNS server DNS working after the fix

The skills that were demonstrated

Virtualisation (VirtualBox) | Linux command line | User accounts and file permissions | Package management (apt) | Network troubleshooting (ping, nslookup, ip, resolvectl) | DNS fundamentals | Snapshots | Structured troubleshooting and documentation
