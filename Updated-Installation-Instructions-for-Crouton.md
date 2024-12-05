
**Warning**: crouton appears to be broken for all current releases. At least, for me, crouton has been broken since 126.0.6478.252. Attempting to install crouton may be a waste of your time. You have been warned. For me, the latest release which still works is 126.0.6478.222.

**Update**: Attempting to install crouton for current releases may corrupt your Chromebook, requiring having to disable & re-enable Developer Mode to fix it.

**Update**: It may yet be possible to install crouton. I managed to install crouton on a Samsung Chromebook 4 (octopus board) with the R130 (stable) update.

**Update**: I also have had success installing crouton, but only on an ARM processor, not AMD. My Chromebook is an Asus Chromebook CM14 (CM1402CM2A-DS44). The downloads folder is still missing, and a USB audio device must be installed if you wish to have sound in your chroot.

***

**Note**: As of ChromeOS version 117, the sudo command can no longer be executed in the crosh shell. It is now necessary to install crouton in VT-2 (ctrl-alt-f2). Login as chronos and type the following commands after downloading crouton (you may wish to printout this page, as you cannot copy and paste to/from VT-2):<br />
**Note**: Note that the position of the ~/Downloads folder has been changed to ~/MyFiles/Downloads, so that your chroot will no longer have an integrated downloads folder. There may be other limitations as well. Good luck!

1. Make crouton executable: `sudo install -Dt /usr/local/bin -m 755 ~/Downloads/crouton`
2. Install some distro, for example: `sudo CROUTON_BRANCH=silence crouton -r focal -t xfce` (the silence branch must always be used, as we lost the ability to compile cras. Also, xenial no longer works correctly.)
3. Login to your chroot: `sudo enter-chroot`
4. One-time install: `sudo apt install ssh`
5. Launch ssh: `sudo /etc/init.d/ssh start` (This must be done each time you enter your chroot after logging out)
6. Go back to ChromeOS with ctrl-alt-f1. Press ctrl-alt-t to open the crosh shell, then type shell and Enter.
7. ssh into your chroot: `ssh foo@localhost` (Note: foo is the username for your chroot. The first time, you'll be asked to accept the password.)
8. Launch your desktop, for example: `sudo startxfce4`
9. To exit your chroot, use your desktop menu, which brings you back to the crosh shell, then press ctrl-d. Finally, flip back over to VT-2 and press ctrl-d again.

A few of these steps can be simplified or automated with tweaks to your chroot or .bashrc file, but the above, hopefully, we get you through the day.

---

For a completely different approach (experimental), please see the following:

[Fixing Crouton Using Chromebrew](https://github.com/dnschneid/crouton/wiki/(CIF000)-Fixing-Crouton-Using-Chromebrew)