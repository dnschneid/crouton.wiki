If you attempt to install bionic beaver, you find yourself in a catch-22 situation. For example, consider the command,

`sudo crouton -r bionic -t xfce`

In this case, the crouton setup script will fail prior to creating the primary user. You cannot enter the chroot manually to fix the error, because the primary user has not been setup. Rerunning the script will not work either. All you can do is to delete the chroot and start over.

The following trick will allow you to install bionic:


1. Install a base system, as follows:

   `sudo crouton -r bionic -t core,audio,cli-extra`

2. Then, after creating the initial user and password, sudo enter-chroot and execute the following:

   `sudo apt-get install xterm xinit`

   The preceding command will install a minimal X11 subsystem.

   Also running the following command resolves an immediate issue with the responsiveness of the trackpad under bionic, which doesn't exist on xenial: `sudo apt-get install xserver-xorg-input-synaptics`. However, **this has been shown to lead to unresponsive keyboard/touchscreen on certain chromebooks** (like the Acer Spin 11).

(SEE ADDENDUM BELOW)

3. Finally, finish your setup with something like,

   `sudo crouton -r bionic -t x11,extension,keyboard -u`

   or whatever targets you wish to create, including desktops such as xfce and gnome. Once you get bionic installed, then it is up to you to tweak everything yourself to make it your own. The above trick is the culmination of many hours of testing to find the quickest, most efficient method of setting up bionic.

***
ADDENDUM: Someone edited my post to suggest installing a mouse driver like synaptics. This is fine and dandy, OK. However, the purpose of my "3 steps" is to get you to the point where you can install a windows manager, like openbox, or a desktop, like LXDE, XFCE, or Gnome. Usually, the mouse driver package will get installed by itself. If not, you have a choice between 2 packages: xserver-xorg-input-synaptics or xserver-xorg-input-libinput. Configuring either to provide tap-to-click involves additional hand-editing of configuration files.

However, your mouse may get pre-configured for you. So before you install an input package manually, first install your working environment, and see what happens. Thanks!