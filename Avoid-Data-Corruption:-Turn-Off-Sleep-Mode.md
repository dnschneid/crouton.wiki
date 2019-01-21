My Acer Chromebook 11 C740 runs Crouton quite well. However, if I'm storing the chroot on an SD card, and the Chromebook goes to sleep, if forgets where my SD card is located. Then, I can't eject it from File Manager or the command line, and have to power down and reboot. Then I have to run a command like,

`sudo fsck /dev/sdb`

and wait for it to clean up the file system: if it even can, that is.

Turn off Screen Lock (under People) and then disable sleep mode (under Device, Power). Do not even allow the screen to turn off if inactive. You can always lock your Chromebook manually of you need to.

Hope this saves you hours of frustration from losing data.

Having said all this, in all honesty, your chroot will likely tend to crash from time to time, especially if you have only 2 GB RAM and a 16 GB SSD, as does my C740. Crouton is the cleverest script I have ever seen for running Linux in a chroot jail. However, if you wish for greater stability, a full Linux install is the way to go.