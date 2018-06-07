# Basic Concepts
`sommelier` works by redirecting X11 and Wayland programs to the built-in ChromeOS wayland server. Sadly it currently does not support GPU-acceleration. It was designed for the chrostini VM, however early versions of it can be used within crouton with relative ease.
# Set up
### Download
The first step in setting up sommelier is to download it. The version that works the best with crouton currently is the commit [1382ce084cc40790340d672e8b62ec47733cb860](https://chromium.googlesource.com/chromiumos/containers/sommelier/+/1382ce084cc40790340d672e8b62ec47733cb860). You can easily download it as a .tar.gz file [here](https://chromium.googlesource.com/chromiumos/containers/sommelier/+archive/1382ce084cc40790340d672e8b62ec47733cb860.tar.gz).
Then (within your crouton chroot) extract it with:
```sh
cd ~/Downloads/
mkdir sommelier
mv sommelier-1382ce084cc40790340d672e8b62ec47733cb860.tar.gz sommelier
cd sommelier
tar -xzf sommelier-1382ce084cc40790340d672e8b62ec47733cb860.tar.gz
```
### Installation
After downloading sommelier, the first thing you should do is setup its environment variables. These will need to be set whenever it's run, so you probably should add them to `~/.bashrc`.
```sh
export GDK_BACKEND=wayland 
export CLUTTER_BACKEND=wayland
export XDG_RUNTIME_DIR='/var/run/chrome'
export WAYLAND_DISPLAY=wayland-0
export DISPLAY=:0
```
Next, you'll need to build it. Thankfully, this is relatively simple. First, install the necessary dependencies.
```sh
sudo apt update
sudo apt install -y pkg-config git make xwayland libwayland-dev libgbm-dev gcc libx11-xcb-dev libsystemd-dev libxcb-composite0-dev libxkbcommon-dev libxrender-dev libxtst-dev libpixman-1-dev
```
Then actually build it!  Whilst in sommelier's directory:
```sh
make
```
Then, in order to run sommelier as shown below, make the `sommelierrc` file executable:
```sh
chmod +x sommelierrc
```
Finally, to stop getting a warning when running sommelier (`_XSERVTransmkdir: Owner of /tmp/.X11-unix should be set to root`), change the owner of `/tmp/.X11-unix` to root:
```sh
sudo chown root:root /tmp/.X11-unix
```
### Running sommelier
To run sommelier, simply execute this command in sommelier's directory:
```sh
./sommelier -X --x-display=:0 --no-exit-with-child /bin/sh -c "./sommelierrc"
```
It might be helpful to add that command to a bash file to run it quickly - for example, add the following line to the end of your `~/.bashrc` file (along with the exports listed above):
```sh
alias sommelier='~/Downloads/sommelier/sommelier -X --x-display=:0 --no-exit-with-child /bin/sh -c "~/Downloads/sommelier/sommelierrc"'
```
# You're done!
Now you can use sommelier to run most graphical programs!

Whilst you have sommelier running, run a program (probably from another ChromeOS terminal, having entered your crouton chroot again with something like `sudo enter-chroot`).

If you want to be clever, and have set up the alias above, you can run sommelier in the background with `sommelier &` and then run your graphical program(s) from the same terminal / chroot - sommelier will stop when you exit the chroot.

Note: Programs running through sommelier don't appear to get an icon in the ChromeOS shelf for any of their windows, and you may run into issues if a program goes fullscreen.

![](https://github.com/jcdang/chromeos-ubuntu-sommelier/raw/master/intellij.png)
# Special thanks
Special thanks to jcdang for detailing the steps required to running sommelier at https://github.com/jcdang/chromeos-ubuntu-sommelier.