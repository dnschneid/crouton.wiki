# Basic Concepts
`sommelier` works by redirecting X11 and Wayland programs to the built-in ChromeOS wayland server. Sadly it currently does not support GPU-acceleration. It was designed for the chrostini VM, however early versions of it can be used within crouton with relative ease.
# Set up
### Download
The first step in setting up sommelier is to download it. The version that works the best with crouton currently is the commit [1382ce084cc40790340d672e8b62ec47733cb860](https://chromium.googlesource.com/chromiumos/containers/sommelier/+/1382ce084cc40790340d672e8b62ec47733cb860). You can easily download it as a .tar.gz file [here](https://chromium.googlesource.com/chromiumos/containers/sommelier/+archive/1382ce084cc40790340d672e8b62ec47733cb860.tar.gz).
Then extract it with:
```sh
mkdir sommelier
mv sommelier-1382ce084cc40790340d672e8b62ec47733cb860.tar.gz sommelier
cd sommelier
tar -xzf sommelier-1382ce084cc40790340d672e8b62ec47733cb860.tar.gz
```
### Installation
After downloading sommelier, the first thing you should do is setup its' environment variables. These will need to be set whenever it's run, so you probably should add them to `~/.bashrc`.
```sh
export GDK_BACKEND=wayland 
export CLUTTER_BACKEND=wayland
export XDG_RUNTIME_DIR='/var/run/chrome'
export WAYLAND_DISPLAY=wayland-0
export DISPLAY=:0
```
Next, you'll need to build it. Thankfully, this is relatively simple. First, install the necessary dependencies.
```sh
sudo apt install -y pkg-config git make xwayland libwayland-dev libgbm-dev gcc libx11-xcb-dev libsystemd-dev libxcb-composite0-dev libxkbcommon-dev libxrender-dev libxtst-dev libpixman-1-dev
```
Then,
```sh
cd sommelier
make
```
### Running sommelier
To run sommelier, simply execute this command in sommelier's directory:
```sh
./sommelier -X --x-display=:0 --no-exit-with-child /bin/sh -c "./sommelierrc"
```
It might be helpful to add that command to a bash file to run it quickly.
# You're done!
Now you can use sommelier to run most graphical programs!
![](https://github.com/jcdang/chromeos-ubuntu-sommelier/raw/master/intellij.png)
# Special thanks
Special thanks to jcdang for detailing the steps required to running sommelier at https://github.com/jcdang/chromeos-ubuntu-sommelier.