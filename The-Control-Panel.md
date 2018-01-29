# The Control Panel:


Once you opened a connection you will face the main Control Panel 

![](http://148.251.233.147/wiki-images/OpenConnectionBluredNumbered.JPG)

## 1)

### The Taskbar:
At the very top you have the Taskbar where you can select between different open connections. We now have “Server3” selected.

### AT:
Stands for “All Transaction” and shows the total number of transactions a neighbor has sent.
_Note that when you have Neighbor Refreshing enabled, that this value will get reset to 0 on every refresh cycle._ 

### IT:
Stands for “Invalid Transactions” and shows the total number of invalid transactions that the Iota Client rejected.

### NT:
Stands for “New Transactions” and shows the total number of transactions that the Iota Client received which it didn’t have in the Database yet.

### 24h%:
Shows how many percent of the last 24 hours a neighbor was active.
_Note that this value will start at 0 when you add a new neighbor and will rise within 24 hours if the neighbor is active_

### 7d%:
Shows how many percent of the last 7 days a neighbor was active.

### Active:
Allows you to disable a neighbour temporarily without having to remove it from the list
_Note that you will have to click “Save Changes” if you Deactivate/Activate a neighbour this way_

### Neighboring Node Address:
Here is where you will enter the IP or DNS address of a neighbor when adding one (by clicking the “Add” button)

### Description (optional):
Here you should add the contact detail of your neighbor so you know whom to contact in case a neighbor isn’t active anymore

### “Remove” button:
At the bottom left you have the Remove button. Select a neighbor and click “Remove” to delete the neighbor from the list.
_Note that you will have to click the “Save Changes” button to make the removal final_

### “Add” button:
Click “Add” button to add a new neighbour 
_Note that you will have to click the “Save Changes” button to make the addition final_

### “Save Changes” button:
When ever you do any changes to a neighbor you will have to click the “Save Changes” button to apply them to the server












# 2) 

### “Settings” button:
Will open the settings of that specific server
# 
![](http://148.251.233.147/wiki-images/ServerSettingsJPG.JPG)

### ICCR Port:
Set the ICCR Port.
_Note: A ICCR restart is required for this setting to take effect_

### IOTA Folder Location:
Set the installation location of the IOTA client.

### IOTA Stat Command:
Set the IOTA clients start command.
You can find all available command line parameters of the IRI here 
**IMPORTANT:** The `-p` parameter must always be at the very end
On some systems the `-Djava.net.preferIPv4Stack=true` parameter must be used
for the IRI to be able to work properly.
_Note: A restart of the IOTA Client is required for this setting to take effect_

### IOTA Port:
Set the IOTA API port.
This will be the Port the IOTA client uses for the API interface.
_Note: A restart of the IOTA Client is required for this setting to take effect_

### Time For Refreshing IP’s:
Set the time interval (Minutes) in which the Neighbours will get refreshed.
This will make sure that any DNS record changes won’t lead to connection loss.

### “Cancel” button:
Cancel any changes

### “Save” button:
Save any changes and apply them to the ICCR server

# 

#

### “Install IOTA” button:
Install or Update the IOTA Client.
Will use the IOTA Download link specified in the “ICCJ Settings” and install or update the IOTA Client.
_Note: The IOTA Client will get started automatically after installation_

### “Start IOTA” button:
Start the IOTA Client with the start command specified in the “Settings”

### “Stop IOTA” button:
Stop the IOTA Client

### “Delete DB” button:
Delete the Database of the IOTA Client
**IMPORTANT:** Make sure to stop the IOTA Client before deleting the Database

### “Uninstall IOTA” button:
Remove the IOTA Client from the ICCR server

### “ICCR Event Log...” button:
Open the Event log of the ICCR

### “IOTA Log…” button:
Open the IOTA Log

![](http://148.251.233.147/wiki-images/IotaLogWindowJPG.JPG)

Chose “Head” from the dropdown menu to see the beginning of the log.
Chose “Tail” from the dropdown menu to see the latest log output
You can stop the life feed by pressing the pause button and resume it with the play button.

### Console Log:
Shows the ICCJ Event log

# 3)

### Online Status:
![](http://148.251.233.147/wiki-images/helpIcon.png) = Not connected to ICCR

![](http://148.251.233.147/wiki-images/offline-icon.png) = Connected to ICCR, but IOTA client is not running

![](http://148.251.233.147/wiki-images/onLineIconImage.png) = Connected to ICCR and IOTA client is running

### Milestones:
The Latest milestone in the Database

### Solid Milestones:
The Latest solid Milestone in the Database
_Note: If the “Solid Milestone” number is equal to the to the “Milestone” number your node is synced_

#
#

**Continue to next page:** [ICCJ Settings](https://github.com/bahamapascal/iccj/wiki/ICCJ-Settings)