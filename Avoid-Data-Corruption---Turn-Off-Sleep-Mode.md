My Acer Chromebook 11 C740 runs Crouton quite well. However, if I'm storing the chroot on an SD card, and the Chromebook goes to sleep, if forgets where my SD card is located. Then, I can't eject it from File Manager or the command line, and have to power down and reboot. Then I have to run a command like,

`sudo fsck /dev/sdb`

and wait for it to clean up the file system: if it even can, that is.

Turn off Screen Lock (under People) and then disable sleep mode (under Device, Power). Do not even allow the screen to turn off if inactive. You can always lock your Chromebook manually of you need to.

Hope this saves you hours of frustration from losing data.