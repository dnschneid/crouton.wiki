#1. As is
#2. Install Android apps
#3. Install crouton
#4. Install "regular" Linux
#5. Sell it on eBay

My choice so far is #4.

My computer is an Acer Chromebook 11 C740 with 16GB SDD and 2GB RAM. A minimal install of LXDE or Lubuntu requires only 2-3 GB. Adding graphics, sound, and video packages, another 2-3 GB. Even after allowing 2 GB for the virtual memory, I still have 7 GB left. Under ChromeOS, you only have 9 GB to play with before doing anything.

The universal problem seems to be getting the internal mic to work. Here is a quote from another article I wrote (please see [Firmware for Your Linux Install](https://github.com/dnschneid/crouton/wiki/Firmware-for-your-Linux-install):

***

From the shell, cd /etc/modprobe.d then ls -l. I find a file called alsa-auron_paine.conf. After executing cat alsa-auron_pain.conf, I see this:

options snd_hda_intel model=auron_paine patch=,auron_paine_alsa.fw

Ah ha!!! Gotcha!!! You will need to copy alsa-auron_paine.conf to /etc/modprobe.d, and auron_pain_alsa.fw to /lib/firmware.

After this, reboot your Linux install and use alsamixer to configure your sound card: the built-in mic now works!!!

***

#5 is only partially tongue-in-cheek. To me it is fascinating to watch Google develop a market for the web-oriented device.

Thank you, David Schneider & company for crouton! It has helped me to learn much about my Chromebook!