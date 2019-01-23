## Just a simple tutorial to install A Chroot environment to USB or SD card

* Step 1 - Format SD/USB 

Open up ¨Crosh¨ by pressing ctrl+alt+t. (durr)

`crosh> shell`

`chronos@localhost / $ sudo su`

`localhost /  # fdisk -l`

`...`

`localhost / # umount /dev/sdb1` or unmount your removable media in the GUI.

`localhost / # mkfs -t ext4 /dev/sdb1`

**NOTE: replace `/dev/sdb1` with the listed name of the external drive. **

The system will automatically rename your sd card to: _**SD Card**_
You can also use this resource to help you as well. (This way is harder and more complex.)
[https://github.com/dnschneid/crouton/wiki/Format-external-storage](https://github.com/dnschneid/crouton/wiki/Format-external-storage)

* Step 2 - Super Simple

Unplug and plug back in your removable storage.

* Step 3 - Installation

`sudo sh -e ~/Downloads/crouton -r DISTRO -t xiwi,ENVIRONMENT -p '/media/removable/SD Card'`

Replace `DISTRO` with the distribution you wish to install and replace `ENVIRONMENT` with the desktop environment that you wish. If you wish to install crouton without the Web Store attachment, just take out `xiwi,` when installing.

* Step 4 - How To Run External Chroot

`sudo sh '/media/removable/SD Card/bin/ENVIRONMENT' `

change ENVIRONMENT to what desktop environment you have and _**SD Card**_ to the name of your external drive.

### HELP! It died and I need to clear the carcass.

`sudo rm -r '/media/removable/SD Card/chroots/DISTRO'`

 Replace DISTRO with whatever name of instalation (wheezy, jessie, stretch, buster, sid, Kali-Rolling, trusty, and xenial.) NOTE: there are other versions however, they may require extra effort to get them working.

**NOTE:** If at any point it outputs something along the lines of: `/media/removable/SD/... is not a valid prefix` Then you need to add a back slash after **_SD_** in **_SD CARD_** This is to tell the computer that there is a space and not just the end of the folder name.   Ex: `/media/removable/SD\ Card/...`



***
* Tip

Some external media will disappear after system suspend, prevent that by disabling power management or installing [Keep Awake](https://chrome.google.com/webstore/detail/keep-awake/bijihlabcfdnabacffofojgmehjdielb)