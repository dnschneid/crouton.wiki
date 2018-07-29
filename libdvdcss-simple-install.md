The following procedure should work for any debian or ubuntu release. Go to the following page:

[https://www.videolan.org/developers/libdvdcss.html](https://www.videolan.org/developers/libdvdcss.html)  

Follow the instructions to add 2 new lines to your `/etc/apt/sources.list` and then download the verification key. If you have the crouton extension, you can easily copy and paste to accomplish this.

The only trick is knowing the proper package name. Here is what you need to do after installing the key:  

    sudo apt-get update  
    sudo apt-get install libdvdcss2  

And now you're done!