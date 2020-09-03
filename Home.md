Welcome to the screenly-ose wiki!

How to get the Log out of screenly for reporting issues:

ssh into the Pi, if you are not sure what this means, and you are windows:

1. download putty (http://www.chiark.greenend.org.uk/~sgtatham/putty/)
2. leave everything else as default, change the Host Name to the name or ip address of your pi then click open
3. a black screen will pop up with "login as:" written
4. login as pi with the password raspberry (or whatever you changed it to)

navigate to the /tmp folder (try cd ./tmp)
open the log file with nano screenly_viewer.log

in putty, to copy something simply select it, that its it, it's now magically in your clipboard ready for pasting.

# Console Access
To access the console while Screenly OSE is Running Simply hit `CTRL + ALT + F1`

# Enabling SSH
If you have installed via a newer NOOBS Installer SSH is disabled by default. To Enable it:

1. Connect via the Console (`CTRL + ALT + F1`)
1. Login using the default user name and password (`pi`\'raspberry`)
1. Execute `sudo raspi-config`
1. Select `Interfacing Options`
1. Navigate to and select `SSH`
1. Choose `Yes`
1. Select `Ok`
1. Choose `Finish`

You should now be able to SSH into the Pi

It is highly recommended that you change the default password if you intend to connect your Pi to the outside world.

# Alternative way to enable SSH
1. Mount the SD card with NOOBS installed to a computer
2. Go into the /boot/ partition
3. Create an empty file and name it ssh or ssh.txt (case sensitive)
4. That's it, that system will now have SSH enabled when booted

# Updating Screenly
From a Console Run:

`bash <(curl -sL https://www.screenly.io/install-ose.sh)`

# Accessing the SQLite Database
**This section is for power users only; DO NOT mess around with the database unless you know what you are doing**

The SQLite Database can be found here: `~/.screenly/screenly.db`

Its a SQLite Database and can be modified with the sqlite3 CLI. The schema is relatively straight forward if you are a developer; the columns of most interest to you will be `name` and `is_enabled`. In addition `start_date` is useful if you want to use this in a disconnected manner.

# Wi-fi Setup

On first boot your OSE player will check if there is any active network connection (such as Ethernet with DHCP). If there isn’t one, then the Pi will create a local wifi network and display the SSID and PW on the screen. Using your phone or computer connect to this network and navigate to the URL displayed on the screen. (Ex: Screenly.io/wifi)  This will take you to the network setup page for your OSE player. If you are not connected to the network that the player is generating then you will be redirected here. 
