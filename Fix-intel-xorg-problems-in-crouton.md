Moderator(s): This entire post needs to be deleted. Following these instructions will likely make it impossible to watch videos.

***

This may no longer be an issue. I just installed a fresh chroot,

`sudo sh ~/Downloads/crouton -r trusty -t lxde,xorg,xiwi,keyboard`

and fired it up with no problems whatsoever:

`sudo startlxde -b -X xorg'

~James
***
This is going to be tricky. Regardless of your release and target, there are several possible problems you can have while running your chroot with xorg:

1. Black screen when entering the chroot desktop
2. Black screen when your Chromebook goes to sleep
3. Black screen after exiting your chroot desktop

If you have an Intel graphics processor, the following hack may work:

1. Update your chroot with the -u parameter: e.g., `sudo sh ~/Downloads/crouton -r trusty -u`
2. Enter your chroot with `sudo enter-chroot` and then go  

   `sudo cp /etc/crouton/xorg-intel-sna.conf /etc/crouton/xorg-intel-uxa.conf`  

3. Now comes the tricky part. Edit /etc/crouton/xorg-intel-uxa.conf to look like this:  

         # Copyright (c) 2016 The crouton Authors. All rights reserved.  
         # Use of this source code is governed by a BSD-style license that can be  
         # found in the LICENSE file.  
        
         # On Intel platforms with FBC enabled, in order to see anything we need to use  
         # the SNA driver with the TearFree option.  
    
         Section "Device"  
            Identifier "Intel Graphics SNA+TearFree"  
            Driver     "intel"  
              #Option "AccelMethod" "sna"  
              #Option "TearFree" "true"  
              Option      "AccelMethod" "uxa"  
        EndSection  

Finally, you will need to add the following line to /etc/rc.local:

`cp /etc/crouton/xorg-intel-uxa.conf /etc/crouton/xorg-intel-sna.conf`

Be sure to enter the line above the exit 0. Here is what my own /etc/rc.local looks like:  

    #!/bin/sh -e  
    #  
    # rc.local  
    #  
    # This script is executed at the end of each multiuser runlevel.  
    # Make sure that the script will "exit 0" on success or any other  
    # value on error.  
    #  
    # In order to enable or disable this script just change the execution  
    # bits.  
    #  
    # By default this script does nothing.  
      
    coutonpowerd -i &  
    cp /etc/crouton/xorg-intel-uxa.conf /etc/crouton/xorg-intel-sna.conf &  
      
    exit 0  

Note the & at the end of each command: this is essential, as without it, the /etc/rc.local could hang and not complete, leaving you in limbo.  The croutonpowerd -i (inhibit) is essential to prevent your Chromebook from falling asleep while the chroot is running: this needs to be a separate tutorial, but I included it here for completeness. If the /etc/rc.local file does not exist, you will need to create it and then go  

`sudo chmod 755 /etc/rc.local`

After all this exit your chroot, reboot the Chromebook, and then try starting your chroot with the xorg target.