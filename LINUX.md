In your own words, please list out the process for setting a static IP address on CentOS Linux  (you did this in the lab and it is documented in the video and the wiki links)  Provide a link to your tech journal article. (2 points)
sudo nmtui 
go to edit connection
change the IPv4 from automatic to manual and then press show and change it save the configuration back, quit and re-start the network manager and if you want you can verify by doing IP addr show

What is a shell in Linux? 
shell is a program that makes you interact with the operating system with commands examples are bash

What is the difference between su and sudo -i?
su needs your root password and will stay as root until you type exit

sudo-i needs your password and only gives you temporary access to root 


You know parts of the command you want to use to accomplish something, yet need to know more about the command and what options there are first. Where can you look in Linux to find additional information about a specific command?.  Provide a screenshot 

ls --help
