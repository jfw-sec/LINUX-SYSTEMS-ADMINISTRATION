## 1. SERVER'S OPERATING SYSTEM 
- To see all information on the server's operating system , we use the following command;
```
cat /etc/os-release
```

- **/etc/os-release** is the file that contains the information about the linux distribution.
![SERVERKERNEL.png](../screenshots/SERVERKERNEL.png)

##   2. 	KERNEL VERSION & ARCHITECTURE
- To see the  kernel version we use:
```
uname -r
```
, while the more detailed information about the kernel and its architecture we use:
```
uname -a
```
![KERNELINFO.png](../_resources/KERNELINFO.png)
- The kernel is the core component that manages hardware and software resources, while the shell is where we interact with the operating system.

## 3. USER AND SYSTEM IDENTITY
- To see your username we use:
```
whoami
```
, and to see your user id and group memberships we use:
```
id
```
- We can also look at our machine's  hostname:
```
  hostname
```
and additional system information is retrieved by:
```
hostnamectl
```
![USERID.png](../_resources/USERID.png)

## 4. HARDWARE RESOURCES
- To see  the processor's architecture, CPU count and available cores:
```
lscpu
```

- To see info on memory we use:
```
free -h
```
, which shows RAM and swap usage in human readable form.
- To see storage devices and their partitions:
```
lsblk
```

- And we can also use:
```
df -hT
```
to look at mounted filesystems, their types, capacities and available space.
![MEMORYINFO.png](../_resources/MEMORYINFO.png)
- As we can see i have allocated this machine 4Gigs of RAM and 30Gigs or storage.
- You can also detect and see what hardware components on the system on which the utility is installed using:
```
lspci
```
![LSPCI.png](../_resources/LSPCI.png)

## 5. INSPECT NETWORK CONFIGURATION
- To check for the machine's network interface and ip address:
```
ip addr
```
- To look for the machines routing table:
```
ip route
```

- To see ip addresses assigned to the hostname, we can also use:
```
hostname -I
```

- I also pinged some public IP addresses and DNS's to test for IP connectivity.
```
ping -c 4 1.1.1.1

ping -c 4 google.com
```
![PING.png](../_resources/PING.png)

## 6. FILE NAVIGATION
- To see your current path:
```
pwd
```
- To find the path to a certain file :
```
which apt
```
- Finding a file:
```
find /etc -name "*.conf" 2>/dev/null
```
in this instance we are looking for all files in the **/etc** directory that end with **.conf** and sending all errors to the /dev/null 'blackhole'.

