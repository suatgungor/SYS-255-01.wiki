Open Server Manager.
Click on Add roles and features.
Navigate to and select the server "FS01-Suat" from the server pool.
Check the box next to DHCP Server to select it for installation.
In the Features section, under Remote Server Administration Tools > Role Administration Tools, check the box next to DHCP Server Tools.
Continue to the installation summary page.
Click Install to begin the installation of the DHCP Server on "FS01-Suat".
Open Server Manager on each server.
Click on Add Roles and Features.
Proceed through the wizard until you reach the server selection page and ensure DHCP Server Tools are included in the installation for each server.
Complete the installation on each server.
After installations are complete, on AD01-Suat, open Server Manager.
In the left pane, click on Tools and select DHCP to open the DHCP Management Console.
In the DHCP console, expand the server list and right-click on FS01-Suat.
Choose DHCP Manager from the context menu.
In the DHCP Manager, navigate to the scope settings.
Right-click on the existing scope you want to modify and select Properties.
Change the IP address range to start at 100 and end at 250.
Save the changes to apply the new scope settings.