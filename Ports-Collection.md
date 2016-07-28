## Descent 1
#### Dependences Libraries
```
» SDL1 Simple DirectMedia Layer
```
```
apt-get install -y libphysfs1
```

#### Sources / Repositories
```
mkdir /vemu/descent1
cd /vemu/descent1
```
```
wget https://www-user.tu-chemnitz.de/~heinm/dxx/deb/d1x-rebirth_0.58.1-1_armhf.deb
wget http://www.dxx-rebirth.com/download/dxx/res/d1xr-hires.dxa
wget http://www.dxx-rebirth.com/download/dxx/res/d1xr-sc55-music.dxa
```
#### Compile / Installation
```
dpkg -i ./d1x-rebirth_0.58.1-1_armhf.deb
```

#### Launch Application
```
/usr/games/d1x-rebitrh
```

#### Data Files Location
```
/vemu/descent/d1x-rebirth
```

In order to play this game you need original game data.
Unless you have original Descent CD (or shareware episode) you can get
DRM-free version of Descent1 from Good Old Games (GOG.com) and extract game data files using "innoextract (>= 1.3)" utility.

The following files are needed to be placed to "~/.d1x-rebirth":
```
    DESCENT.HOG
    DESCENT.PIG
```
Optional multiplayer missions can be copied to "~/.d1x-rebirth/missions":
```
    CHAOS.HOG
    CHAOS.MSN
```

#### Configuration file
Copy configuration file template to game directory and customise it if necessary:

```
    mkdir ~/.d1x-rebirth ; \
    cp /usr/share/doc/d1x-rebirth/examples/*.ini ~/.d1x-rebirth/
```

#### Addons

The following addons can be downloaded from

```
    http://www.dxx-rebirth.com/addons/
```

They are to be saved to
```
    ~/.d1x-rebirth
```

#### High Resolution pack (recommended)
Optional high resolution pack contains enhanced (640x480) menu and briefing images and fonts.
```
    mkdir ~/.d1x-rebirth ; cd ~/.d1x-rebirth ; \
     wget --continue --timestamping http://www.dxx-rebirth.com/download/dxx/res/d1xr-hires.dxa
```

#### Soundtrack in OGG format – SC-55 Version

This AddOn Pack will add a new version of the game’s original Soundtrack to DXX-Rebirth. For an authentic gaming experience, all music was recorded with the Roland Sound Canvas SC-55 MIDI Module as they were meant to be heard in the 90s.
```
    mkdir ~/.d1x-rebirth ; cd ~/.d1x-rebirth ; \
    wget --continue --timestamping http://www.dxx-rebirth.com/download/dxx/res/d1xr-sc55-music.dxa
```

#### Soundtrack in OGG format – OPL3 Version

This AddOn Pack will add a new version of the game’s original Soundtrack to DXX-Rebirth. For a nostalgic gaming experience, all music was recorded with the Yamaha YMF262 OPL3 Soundchip.
```
    mkdir ~/.d1x-rebirth ; cd ~/.d1x-rebirth ; \
    wget --continue --timestamping http://www.dxx-rebirth.com/download/dxx/res/d1xr-opl3-music.dxa
```

## Descent 2

#### Dependences Libraries
```
» SDL1 Simple DirectMedia Layer
```
```
apt-get install -y libphysfs1
```
#### Sources / Repositories
```
mkdir /vemu/descent2
cd /vemu/descent2
```
```	
wget https://www-user.tu-chemnitz.de/~heinm/dxx/deb/d2x-rebirth_0.58.1-1_armhf.deb
wget http://www.dxx-rebirth.com/download/dxx/res/d2xr-sc55-music.dxa
```	
#### Compile / Installation
```	
sudo dpkg -i ./d2x-rebirth_0.58.1-1_armhf.deb
```
#### Data Files Location
```
/usr/share/games/d2x-rebirth
```
#### Launch Application
```
/usr/games/d2x-rebitrh
```
## Doom
#### Dependences Libraries
» SDL1 Simple DirectMedia Layer
```
apt-get install gcc build-essential libsdl1.2-dev libsdl1.2debian libsdl-image1.2 libsdl-image1.2-dev libsdl-mixer1.2 libsdl-mixer1.2-dev libsdl-net1.2 libsdl-net1.2-dev timidity
```
```
git clone https://github.com/rheit/zdoom.git
```
#### Sources / Repositories
```
mkdir /vemu/zdoom
cd /vemu/zdoom
```
#### Compile / Installation
```
:q
cmake -DCMAKE_BUILD_TYPE=Release
make -j4
```
#### Data Files Location
```
mkdir /usr/share/doom
cd /usr/share/doom
```
```
wget http://ftp.floorchan.org/wads/prboom-plus.wad
adding /usr/share/doom/doom.wad
adding /usr/share/doom/prboom-plus.wad
```
#### Launch Application
```
root@raspberrypi:/usr/local/games# ./prboom-plus
```
## Quake 1
#### Dependences Libraries
```
» SDL2 Simple DirectMedia Layer
```
```
apt-get install libtxc-dxtn-s2tc-bin libtxc-dxtn-s2tc-dev
```
#### Sources / Repositories
```
mkdir /vemu/quake1
cd /vemu/quake1
```
```
wget https://github.com/autonomous1/darkplacesrpi/archive/dprpi_v1.1.zip
```
#### Compile / Installation
```
unzip dprpi_v1.1.zip
mv darkplacesrpi-dprpi_v1.1/* .
dpkg -i darkplaces-rpi.deb
```
#### Data Files Location
```
```
#### Launch Application
```
/usr/bin/darkplaces-sdl
```
## Quake 2
#### Dependences Libraries
```
» SDL1 Simple DirectMedia Layer
```
```
apt-get install libsdl1.2-dev libvorbis-dev libogg-dev zlib1g-dev libjpeg8-dev
```
#### Sources / Repositories
```
mkdir /vemu/quake2
cd /vemu/quake2
```
```
wget http://sheasilverman.com/rpi/raspbian/quake2Bin.zip
```
#### Compile / Installation
The sound is disabled by default due to issues in the ALSA drivers. 
You can reactivate it by commenting the set s_initsound 0 line in the yq2.cfg.
#### Data Files Location
aa
```
```
#### Launch Application
aa
```
/vemu/quake2/quake2Bin/quake2Bin
```
## Quake 3
#### Dependences Libraries
```
» SDL1 Simple DirectMedia Layer
```
```
apt-get install git gcc build-essential libsdl1.2-dev
```
#### Sources / Repositories
```
mkdir /vemu/quake3
cd /vemu/quake3
```
Obtain the source code with this little command:
```
git clone https://github.com/raspberrypi/quake3.git
```
#### Compile / Installation
This lets you install the Quake 3 source code! Now the complex bit! We now have to edit the script that does the compilation. To access this script from the terminal use this command:
```
vi build.sh
```
The first line (8) you are looking for starts ARM_LIBS, if you cannot see it, press Ctrl-W and type ARM_LIBS followed by the return key. 
Change it so it says this:
```
ARM_LIBS=/opt/vc/lib
```
You also need to change the line (16) that starts INCLUDES, change it to this:
```
INCLUDES="-I/opt/vc/include -I/opt/vc/include/interface/vcos/pthreads"
```
The final line (19) to change starts CROSS_COMPILE:
```
#CROSS_COMPILE=bcm2708-
```
Save the file by pressing Ctrl-X followed by Y and finally return. Now you can begin the compilation process by typing `./build.sh` the process takes approximately 30 minutes.

Once that has finished you need to download the pak files... This lets the game function! Now type:
```
wget http://dl.dropbox.com/u/1816557/Q3%20Demo%20Paks.zip
```
#### Data Files Location
MAKE SURE THEY ARE SAVED TO THE 'baseq3' FOLDER. OTHERWISE THE GAME WONT WORK. The directory tree should look like this (using the default Pi user). AND THEN IN THE 'baseq3' there should be your PAK files. :) Happy?
```
home
pi
quake3
build
release-linux-arm
baseq3
```
#### Launch Application
Running the game... In order for you to run the game you have to be in the right directory.... 
To get there type this command: 
```
cd /quake3/build/release-linux-arm/
```
NOW to start your game.... Horay! Use this little line of code:
```
sudo ./ioquake3.arm
```

## Scumm

Install scummvm and the OpenGL software rasterizer, since the touch screen frame buffer does not support the hardware OpenGL engine that the Pi provides. This will also install dri drivers and some OpenGL utilities, such as glxgears to test performance.
```
sudo apt-get install mesa-utils libgl1-mesa-dri libgl1-mesa-swx11
```

#### Sources / Repositories
aa
```
wget http://scummvm.org/frs/scummvm/1.8.1/scummvm-1.8.1-raspberrypi.tar.gz
```

#### Configuration
Easiest way to do this is to edit `~/.scummvmrc` (you have to have run ScummVM at least once for this) and edit the `[scummvm]` section to have these lines.

#### Data Files Location
aa
```
mkdir /vemu/roms/scummvm
```
#### Launch Application
aa
```
cd /vemu/scummvm
/vemu/scumm/scummvm --fullscreen --joystick 
```