Welcome to the Ethernet-Troubleshooting wiki!

This is a list of methods I used to troubleshoot my network problems with Homeplug.  

Homeplug  
-Hold for button down for x seconds ( 2<x<10 ) and release on both Homeplugs (non-simultaneously) to set up connection.  
-Hold button down for more than 10 seconds and release to reset Homeplug.  

Windows PC  
-After the Homeplug connection was established, the problem "Unidentified Network, No network access" appeared  
-Run cmd.exe as **administrator**   
-Commands ran:   
    -netsh int ip reset c:\resetlog.txt  
    -netsh winsock reset catalog  
    -ipconfig /release   
    -ipconfig /renew  

-Uninstalled Bonjour  

-Changed IPV4 to Manual  
    -IP Address: 192.168.0.103  
    -Subnet Mask: 255.255.255.0  
    -DNS: 8.8.8.8  

-Disable and re-enabled LAN adapter multiple times in between  
  
No success till this point  
  
-Plugged ethernet cable into router (Cylinder) instead of modem(Rectangle box)  
Error message changed to "No **Internet** access  
  
-Changed IPV4 back to automatic  
Internet connection restored  

Methods I didn't try:  
-Disable all firewall services, any potential connection blockers  
-Upgrading network drivers  

Sources I didn't try:  
http://helpdeskgeek.com/windows-7/fix-unidentified-network-and-no-network-access-in-windows-7/  
http://www.briteccomputers.co.uk/posts/fix-unidentified-network-and-no-network-access/  
http://www.sevenforums.com/network-sharing/17628-once-more-no-network-access-unidentified-network-4.html  