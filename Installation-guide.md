This document is a guide for installing snowman from the web to a single computer.
# Introduction
To install snowman it is recommended to use a stand alone computer especially for snowman.

![example zotac snowman hardware](images/snowmanZotac.jpg)

# Set up the Computer (enable Automatic boot)
## Zotac ID14
  * Press DEL to enter the BIOS
  * Go to PowerManagement tab
    * Go to "Restore From AC Power Loss"
    * Switch to "Power On"
  * Go to "Save & Exit" tab
    * Go to Save options
    * Press enter (Save configuration and exit - yes)

## Zotac ID18
  * Press DEL to enter the BIOS
  * Go to the "Power" tab
    * Switch "Enable Hibernation" to "Disabled"
    * Switch "Restore AC Power Loss" to "Power On"
  
  * Go to the "Features" tab
    * Go to CPU configuration
      * Switch "Intel Virtualization Technology" to "Enabled"
  * Press F10 to save and exit.

If you install Ubuntu from a USB Flash drive:
  * Go to "Boot" tab
    * Go to Hard Drive BBS Priorities
      * Select "USB Flash Memory" as "Boot Option #1"


# Install Ubuntu (14.04 LTS) and snowman on a computer
## Get Ubuntu
Download Ubuntu from the [ubuntu website](http://www.ubuntu.com/download/desktop/thank-you?country=DE&version=14.04&architecture=amd64) and copy the image to your favorite USB flash drive. Snowman requires 64-bit computing.

## Start the computer
Start the system and choose your favorite language (english is recommended).
Select "install ubuntu".

## Install Ubuntu to the computer
  * Select again your favorite language and press "Continue" ("English" is recommended).
  * Enable "Download updates while installing" and "Install this third-party software". Press "Continue". **Note: Download is only available if Ubuntu already is connected to the internet.**
  * Select the default "Erase disk and install Ubuntu".
  * Enable "Use LVM with the new Ubuntu installation"
  * Press "Continue"
  * Press "Install Now"
  * Select your Timezone city (e.g. New York) and press Continue.
  * Select your keyboard layout (e.g. English (US)) and press Continue.

***

  * Enter a username. (e.g. zotac01)
  * Enter a computer name. (e.g. zotac01mycompany)
  * Enter a username. (e.g. zotac01)
  * Enter a password.
  * Select "Log in automatically"
  * Press "Continue".

## Configure Ubuntu
### Brightness & Lock
Press the Ubuntu button, search for "Brightness & Lock" and open it.
  * Select in the box "Turn screen off when inactive for": "Never".
  * Turn "Lock" to "off".
  * Uncheck "Require my password when waiking from suspend".
Close the window.

### Appearance
Press the Ubuntu button, search for "Appearance" and open it.
Optional:
Switch to *Colors & Gradients* and choose black as *Solid Color* background.

Go to the tab "Behavior".
  * Select the radio button "In the window's title bar" and close the window.


## Software & Updates
Press the Ubuntu button, search for "Software & Updates" and open it.
Go to the tab "Updates".
  * Select in the box "Automatically check for updates": "Never".
  * Select in the box "Notify me of a new Ubuntu version": "Never".
Press "Close" to close the window.

### Install addintional software
```bash
sudo apt-get install aptitude curl screen streamer libav-tools dconf-editor tmux htop openssh-server vim autoconf openjdk-7-jre-headless unity-tweak-tool apache2 php5-gd libapache2-mod-php5 libapache2-mod-xsendfile apache2-utils libav-tools x264 libx264-142 libx264-dev libavcodec-extra-54 x11vnc php5-json
```

## Remove unused software
```bash
sudo apt-get remove --purge libreoffice* thunderbird*
```

## Update all installed software
```bash
sudo aptitude upgrade
```

## Clean software
```bash
sudo apt-get clean
sudo apt-get autoremove
```

## add GRUB_RECORDFAIL_TIMEOUT
Headless: _If the system power off during a power outage, it could be possible that the bootloader waits for your input._

```bash
sudo bash -c "echo -e \"\nGRUB_RECORDFAIL_TIMEOUT=0\" >> /etc/default/grub"
sudo update-grub
```

## add GRUB_RECORDFAIL_TIMEOUT
Headless: Don't ask when fs needs checking

```bash
sudo bash -c "echo -e \"\nFSCKFIX=yes\" >> /etc/default/rcS"
sudo update-grub
```

## Download and unzip snowman
Download the repository to your home directory and unpack it:
```bash
cd ~
wget https://github.com/bernardladenthin/snowman/archive/master.zip
unzip master.zip
```
Snowman is now in the folder ~/snowman-master/

## setup x11vnc
Set the password
```bash
read -s -p "Type a password for x11vnc: " password
sudo x11vnc -storepasswd $password /etc/x11vnc.pass
```
Automatic start up x11vnc.
```bash
sudo cp ~/snowman-master/configurations/ubuntu14.04/x11vnc.conf /etc/init/
```

## DNS Host
I recommend the service [dtdns.com](https://www.dtdns.com/)

```bash
read -p "Type the client name for dtdns: " client
read -s -p "Type a password for dtdns: " password
sudo crontab -l | { cat; echo "*/20 * * * * wget --quiet --spider --timeout=0 --tries=1 \"www.dtdns.com/api/autodns.cfm?id=$client.dtdns.net&pw=$password\""; } | sudo crontab -
```

## ServerName
Add the ServerName to the apache configuration.

In example the same as the hostname:
```bash
sudo bash -c "echo -e \"\nServerName $(hostname)\" >> /etc/apache2/apache2.conf"
```

## Configure the webserver
### Apache Core Features
Enable the [Apache Core Features](http://httpd.apache.org/docs/current/en/mod/core.html) and patch the files
   * `/etc/apache2/sites-available/default` and
   * `/etc/apache2/sites-available/default-ssl`.
```bash
sudo patch -d /etc/apache2/sites-available/ < ~/snowman-master/configurations/ubuntu14.04/sites-available.diff
sudo a2enmod rewrite
sudo service apache2 restart
```

## Build and install snowman
Build and install core utilities:
```bash
cd ~/snowman-master/snowman-py-avconv
sudo make install
```
Install webserver components:
```bash
sudo cp -R ~/snowman-master/snowman-php-server/ /var/www/html/
sudo cp -R ~/snowman-master/snowman-html5-app/ /var/www/html/
sudo chown -R www-data:www-data /var/www/html/
```
add a cron job to create an archive
```bash
sudo crontab -l | { cat; echo "*/5 * * * * wget --quiet --spider --timeout=0 --tries=1 \"localhost/snowman-php-server/createarchive.php\""; } | sudo crontab -
```

add a cron job to clean the archive directory 4 times a day
```bash
sudo crontab -l | { cat; echo "* */6 * * * wget --quiet --spider --timeout=0 --tries=1 \"localhost/snowman-php-server/purgearchive.php\""; } | sudo crontab -
```

## safety measures
Automatic reboot at night:
```bash
sudo crontab -l | { cat; echo "0 4 * * * /sbin/shutdown -r +4"; } | sudo crontab -
```
sync every minute:
```bash
sudo crontab -l | { cat; echo "* * * * * sync"; } | sudo crontab -
```

## Install and configure snoman-java-imager
```bash
sudo mkdir -p /var/snowman
sudo cp ~/snowman-master/binaries/snowman-java-imager/* /var/snowman/
sudo chmod -R 775 /var/snowman/
```

## Patch rc.local
```bash
sudo bash -c "patch -d /etc/ < ~/snowman-master/configurations/ubuntu14.04/rc.local.patch"
```

## Protect the protected directory
```bash
sudo mv /var/www/html/snowman-php-server/protected/denyall.htaccess /var/www/html/snowman-php-server/protected/.htaccess
```

## Configure snowman
### Configure the record script
Copy the example configuration and change it on your own, e.g. change the password.

Copy the example from / to 
Modify the configuration, e.g. change the password.
```bash
sudo cp ~/snowman-master/binaries/snowman-java-imager/conf.js /var/snowman/
sudo nano /var/snowman/conf.js
```
### Configure the webserver
e.g. change the passwords.
```bash
sudo nano /var/www/html/snowman-php-server/config.js.php
```
   * edit, add and delete users
   * choose a good admin passwort
   * add real users
   * add special camera users

## Recommended tools
### Download and install linux-dash
```bash
cd /var/www/html/
sudo wget https://github.com/afaqurk/linux-dash/archive/master.zip
#rm -rf linux-dash-master
sudo unzip master.zip
sudo rm master.zip
sudo chown -R www-data:www-data linux-dash-master
```
## Update snowman-html5-app
```bash
cd ~
rm -rf snowman-master
rm -f master.zip
wget https://github.com/bernardladenthin/snowman/archive/master.zip
unzip master.zip
rm -rf /var/www/html/snowman-html5-app/
sudo cp -R ~/snowman-master/snowman-html5-app/ /var/www/html/
sudo chown -R www-data:www-data /var/www/html/
```
