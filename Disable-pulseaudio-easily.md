In your home directory, open a terminal and type `mkdir .pulse`. Then, `cd .pulse` and create a single file called client.conf, which looks like this:  

`autospawn = no`

That's all folks! Exit your chroot, crank it back up, and pulseaudio will be "dead".  

Afterwards, you can control pulseaudio with `pulseaudio --start` and `pulseaudio --kill`.