Welcome to the networking23 wiki!

Entry 1: Lab 1-1
https://docs.google.com/document/d/1lMqgMEKIygvCogMhrHQtbysf0wJptDalJKUFZMbWAR4/edit

In this lab I checked to make sure my network connectivity worked. the command ipconfig and ipconfig/all is important because it allows me to see my own ip address. The tracert command is good to remember so that I can see all the routers encountered between my computer and any other computers or websites. nslookup is a good command to know so I can find domain names. I didn't run into any problems with this lab. 

Entry 2: Lab 2-1

In this lab I used packet tracer to deploy and cable network devices, and then I used those devices to send a ping between two of them. Important things I learned in this lab are how to use packet tracer for cabling devices and how to send a ping through those devices. I did not run into any problems during this lab. 

Entry 3: Lab 2-2

In this lab I used the command prompt and Wireshark to ping addresses and capture packets from those pings. A useful thing I learned in this lab is how to capture packets with Wireshark. To find a MAC address you have to open the command prompt and type "ipconfig/all". The only problems I had with this lab is that I forgot my password to log in, to fix this I just made a new Kali VM and saved the password on my phone. The other issue I had was I could answer the question about finding the MAC address of the NIC. I even tried to search how to do it and I am still confused.

Entry 4: Lab 3-1

In this lab I analyzed captures for ARP packets. Some important commands to remember would be "arp -d" which clears your arp cache. I did not run into any problems with this lab. 

Entry 5: Lab 3-2

In this lab I pinged different IPs and examined the responses from the different addresses. The only real issue I ran into with this lab is that I didn't have a partner to do the last steps with. 

Entry 6: Lab 4-1

In this lab I used packet tracer to set up PCs, connect them to a switch, give them IP addresses and successfully pinged each PC. Important things to remember are how to set up PCs and switches in packet tracer, how to use the command prompt, and how to look up the mac address table which is "show mac-address-table". I did not run into any problems with this lab.

Entry 7: Lab 4-2

In this lab I used packet tracer to send packets in between the PCs and I saw the MAC addresses of the switch and the PCs. To set the gateway address of on workstation in  packet tracer you have to click on the PC you want, then you go to settings and fill in the default gateway line. To set the IP address and subnet mask on different interfaces of a multi-layer switch you have to click on the switch, click on on of the fast Ethernet tabs, and fill in the IP and subnet mask lines. I did not run into any problems.

Entry 8: Lab 4-3
In this lab I used packet tracer to build and observe a simple network with two networks. I used simulation mode to send a packet through the network I created. I got to see the MAC, destination and source address of the packet as it went throughout the network. You can save configurations on routers by going into the config tab of a router and clicking the save NVRAM button. I did not run into any problems with this lab.

Entry 9: Lab 5-1

In this lab I used packet tracer to make and observe a routed network. I had to set up all of the PCs, the switch, and the router and then I gave all the PCs IPs and default gateways. Then I pinged PC0 to PC4 and got a response. When it comes to giving each PC its own IP address I started with 192.168.10.2 and for the default gateway I used 192.168.10.1 on PC0, then for the next two PCs I used 192.168.30.2 and 192.168.30.1 and 192.168.50.2 and 192.168.50.1. For the PC I had to ping I ended up using 192.168.20.2 and 192.168.20.1 because the router had the same IP address as that computer. When it comes to the last step of the lab I didn't do it because the sniffer would not connect to the switch. I tired everything I could think of and even tried to search up how to fix it and I could not figure it out. I also tried to see if it would connect to the hub but it also would not connect to that. 

Entry 10: Lab 5-2

For some reason this lab gave me a really hard time and I could not figure out a way to fix it. I went through and followed all of the steps that the video had and nothing seemed to be wrong. Only one of the PDUs was successful, joyce1 to skiff1. Looked at all of the addresses, clocking speeds, default gateways, and subnet masks and none of the information appeared to be incorrect. All of the connections between the device's were green so I really do not know why it would not work. 

Entry 11: Lab 7-1

I could not figure this lab out because every time I tried to set a address for the gigabit connections on the routers it kept saying that it overlapped with the IP address on the first computer. I tried multiple different things that I thought may work but none of them did.

Entry 12: Lab 10-1

In this lab I used packet tracer to configure routers to use RIP version 2 so that the networks could ping each other. Then I used simulation mode to look at the packet details from one router to another. I did not run into any problems with this lab.

Entry 14: Lab 11-1

In this lab I added VLANS to different switches to create networks throughout a "building". I got all the PC's on their own networks to ping each other and explained why some PC's couldn't ping each other. To set up a VLAN on a switch is you go to the config tab, you click on the VLAN configure tab, then you put a VLAN number and name in and then add it. Then you have to configure the ports to be on whatever VLAN it needs to be on by clicking on the FastEthernet port you want to change on the switch and change the VLAN to the one you want. Then to configure the switches to be able to connect to each other you need to change the gigabit ports to trunk instead of access. After that you just have to connect the pcs to their respective switches on the correct FastEthernet ports and connect the switches to each other on the correct gigabit ports.

Entry 15: Lab 12-2

First I had to configure a wireless router. You have to click on the router and click the GUI tab. Then you have to set the Internet connection type to static IP.
![image](https://user-images.githubusercontent.com/122931092/231222301-b9425211-62d6-4f52-8656-806ec4413c79.png)

Then I went and set the IP address and the default gateway according to what was in the addressing table.
![image](https://user-images.githubusercontent.com/122931092/231222495-8d3c95b7-812b-47fb-935d-5911c7b16691.png)

Then I had to scroll down to the network setup and set the IP address to the wireless routers LAN address and the subnet mask. I also enabled the DHCP server. then you scroll down and save the settings.
![image](https://user-images.githubusercontent.com/122931092/231223077-ac24aa73-5277-4951-8433-7c62fdabcfd0.png)

Then I clicked on the wireless tab and set the network mode to Wireless-N Only and changed the SSID to NetworkAB. I then disabled the SSID broadcast.
![image](https://user-images.githubusercontent.com/122931092/231223701-f1902e9c-3095-4cc8-ae2c-af2e93cb7fe0.png)

Then I clicked the wireless security tab and changed the security mode to WPA2 personal and I configured a passphrase. Then I saved the settings.
![image](https://user-images.githubusercontent.com/122931092/231224000-08f996ef-53f9-4af0-a9d5-5b982b27c26d.png)

To create a wireless connection between a laptop and a wireless router you need to open the laptop, go to the desktop tab and then click on the PC wireless option. You click 'new' and then name the profile. Then you click advanced setup and leave infrastructure mode on. Then you have to put in the SSID that you created on the router. 
![image](https://user-images.githubusercontent.com/122931092/231220250-5825e523-a8e3-4e79-b1d4-4098733af648.png)

leave on the Obtain network settings automatically option.
![image](https://user-images.githubusercontent.com/122931092/231220480-f334c189-cfef-44a4-bbb3-aa987d5b3fdf.png)

Change the wireless security to WPA2-Personal.
![image](https://user-images.githubusercontent.com/122931092/231220789-2c3af809-d314-45f8-8c21-6465ff9f5faa.png)

Then you have to type in the key you made on the router. After that click save and connect to network and it should connect.
![image](https://user-images.githubusercontent.com/122931092/231219001-8c4e5ddd-5934-4e2f-86e0-beacc1e5640f.png)

The only trouble I ran into in this lab is I had connected the wired router to the wrong ports on the wireless router and the web server so when I tried to connect to the web server form the laptops it wasn't working. I eventually realized this mistake and switched the connections and it worked. 