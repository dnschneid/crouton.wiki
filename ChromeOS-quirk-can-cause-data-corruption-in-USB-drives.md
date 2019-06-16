The "suspend/resume" is an important power-saving feature of your Chromebook. ChromeOS has a quirk, whereby it can "forget" about your USB drives when it dozes off. If you were creating or updating a chroot at the time, when you log back on, you may discover that your USB drives are no longer mounted, and yet they cannot be ejected by the file manager either. Then you either have to physically remove them or shutdown the Chromebook before getting things back to normal.

In any case, the USB drives can get corrupted beyond repair. This is true even if the chroots you have are mounted locally. There is really no work around once the corruption occurs. But this can be prevented by turning off power management while working with your chroots.

From VT2, you can login as chronos, and execute the command,

`sudo initctl stop powerd`

or within your chroot, you can execute the command,

`croutonpowerd -i &`

The croutonpowerd can be executed as root or as a normal user. It is convenient to place this command in your startup routines.