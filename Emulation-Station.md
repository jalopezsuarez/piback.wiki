## Emulation Station
#### Dependences Libraries
```
apt-get install -y libudev-dev libasound2-dev libdbus-1-dev libraspberrypi0 libraspberrypi-bin libraspberrypi-dev
apt-get install -y libboost-system-dev libboost-filesystem-dev libboost-date-time-dev libboost-locale-dev libfreeimage-dev libfreetype6-dev libeigen3-dev libcurl4-openssl-dev libasound2-dev cmake g++-4.8
```
```
sudo ldconfig
```
#### Sources / Repositories
```
mkdir /vemu/emulationstation
cd /vemu/emulationstation
```
```
git clone https://github.com/Aloshi/EmulationStation
```
#### Set the minimum amount of RAM to the GPU
Set the minimum amount of RAM to the GPU
```
sudo raspi-config
sudo nano /boot/config.txt
# change "gpu_mem = 32" to "gpu_mem = 128" or "gpu_mem = 256", depending on your Pi model
sudo reboot
```
#### Compile / Installation
```
cd EmulationStation
git checkout unstable
# On the RPi 2, you may need to add '-DFREETYPE_INCLUDE_DIRS=/usr/include/freetype2/' before the period.
# See issue #384 on GitHub for details.
cmake -DCMAKE_CXX_COMPILER=g++-4.8 -DFREETYPE_INCLUDE_DIRS=/usr/include/freetype2/
make
```
Install to n to `/usr/local/bin/emulationstation`, you can do:
```
make install
```
#### Reset GPU RAM to normal values and reboot
Reset GPU RAM to normal values and reboot
```
sudo raspi-config
sudo nano /boot/config.txt
# change "gpu_mem = 32" to "gpu_mem = 128" or "gpu_mem = 256", depending on your Pi model
sudo reboot
```


#### Launch Application
Which will let you just type `emulationstation` to run it.
```
emulationstation
```

#### Application Environment Setup Using /etc/profile.d/* (Debian startup process)
When a user logs in, environment variables are set from various places.  That includes `/etc/profile` (for all users). Then all the files in the `/etc/profile.d` directory. Then `~/.bash_profile`, then `~/.bashrc`. A good place to put specific startups is `/etc/profile.d/`.

!IMPORTANT. There is a bug with EmulationStation initialisation. If you boot you RaspberryPi system and EmulationStation is on boot init process, EmulationStation needs the gamepads linked and working before start, otherwise EmulationStation can't recognise these gamepads (bluetooth) and ask you for setup again.

For these reason you can use PiBack application, which block system until a gamepad is detected. Once is detected any gamepad (bluetooth), PiBack goes to background and will monitorize every gamepad keypress to allow you exists from any Emulator with a combination of two keys with a 1 second delay. For example you can use PiBack to exit "FCEUX" emulator with START+SELECT keys pressing it 1 second.

Script that runs on startup. Add the follow to the end of the file `/home/pi/.profile`:
```
[ -n "${SSH_CONNECTION}" ] || /vemu/piback/piback --scan --ini /vemu/piback/piback.ini
[ -n "${SSH_CONNECTION}" ] || nohup /vemu/piback/piback --monitor --ini /vemu/piback/piback.ini > /dev/null 2>&1 &
[ -n "${SSH_CONNECTION}" ] || emulationstation --no-exit > /dev/null 2>&1
```

#### EmulationStation Input Confguration

##### Keyboard Configuration

```
<?xml version="1.0" encoding="UTF-8"?>
<inputList>
   <inputConfig type="joystick" deviceName="Sony Computer Entertainment Wireless Controller" deviceGUID="050000004c0500006802000000010000">
      <input name="left" type="button" id="7" value="1" />
      <input name="right" type="button" id="5" value="1" />
      <input name="up" type="button" id="4" value="1" />
      <input name="down" type="button" id="6" value="-1" />
      <input name="select" type="button" id="0" value="-1" />
      <input name="start" type="button" id="3" value="1" />
      <input name="a" type="button" id="14" value="1" />
      <input name="b" type="button" id="15" value="-1" />
      <input name="pagedown" type="button" id="13" value="-1" />
      <input name="pageup" type="button" id="12" value="1" />
   </inputConfig>
   <inputConfig type="keyboard" deviceName="Keyboard" deviceGUID="-1">
      <input name="a" type="key" id="13" value="1" />
      <input name="b" type="key" id="27" value="1" />
      <input name="down" type="key" id="1073741905" value="1" />
      <input name="left" type="key" id="1073741904" value="1" />
      <input name="pagedown" type="key" id="1073741902" value="1" />
      <input name="pageup" type="key" id="1073741899" value="1" />
      <input name="right" type="key" id="1073741903" value="1" />
      <input name="select" type="key" id="9" value="1" />
      <input name="start" type="key" id="32" value="1" />
      <input name="up" type="key" id="1073741906" value="1" />
   </inputConfig>
   <inputConfig type="joystick" deviceName="8Bitdo NES30 GamePad Joystick" deviceGUID="05000000202800000900000000010000">
      <input name="a" type="button" id="1" value="1" />
      <input name="b" type="button" id="4" value="1" />
      <input name="down" type="axis" id="1" value="1" />
      <input name="left" type="axis" id="0" value="-1" />
      <input name="pagedown" type="button" id="7" value="1" />
      <input name="pageup" type="button" id="6" value="1" />
      <input name="right" type="axis" id="0" value="1" />
      <input name="select" type="button" id="10" value="1" />
      <input name="start" type="button" id="11" value="1" />
      <input name="up" type="axis" id="1" value="-1" />
   </inputConfig>
   <inputConfig type="joystick" deviceName="SFC30 SFC30 Joystick" deviceGUID="030000003512000021ab000010010000">
      <input name="a" type="button" id="1" value="1" />
      <input name="b" type="button" id="4" value="1" />
      <input name="down" type="axis" id="1" value="1" />
      <input name="left" type="axis" id="0" value="-1" />
      <input name="pagedown" type="button" id="7" value="1" />
      <input name="pageup" type="button" id="6" value="1" />
      <input name="right" type="axis" id="0" value="1" />
      <input name="select" type="button" id="10" value="1" />
      <input name="start" type="button" id="11" value="1" />
      <input name="up" type="axis" id="1" value="-1" />
   </inputConfig>
   <inputConfig type="joystick" deviceName="8Bitdo SFC30 GamePad Joystick" deviceGUID="05000000102800000900000000010000">
      <input name="a" type="button" id="1" value="1" />
      <input name="b" type="button" id="4" value="1" />
      <input name="down" type="axis" id="1" value="1" />
      <input name="left" type="axis" id="0" value="-1" />
      <input name="pagedown" type="button" id="7" value="1" />
      <input name="pageup" type="button" id="6" value="1" />
      <input name="right" type="axis" id="0" value="1" />
      <input name="select" type="button" id="10" value="1" />
      <input name="start" type="button" id="11" value="1" />
      <input name="up" type="axis" id="1" value="-1" />
   </inputConfig>
</inputList>
```

##### PS3 Controller EmulationStation

Sample file configuration controls for PS3 controller from `~/.emulationstation/es_input.cfg`
```
<inputConfig type="joystick" deviceName="Sony Computer Entertainment Wireless Controller" deviceGUID="050000004c0500006802000000010000">
	<input name="left" type="button" id="7" value="1" />
	<input name="right" type="button" id="5" value="1" />
	<input name="up" type="button" id="4" value="1" />
	<input name="down" type="button" id="6" value="-1" />
	<input name="select" type="button" id="0" value="-1" />
	<input name="start" type="button" id="3" value="1" />
	<input name="a" type="button" id="14" value="1" />
	<input name="b" type="button" id="15" value="-1" />
	<input name="pagedown" type="button" id="13" value="-1" />
	<input name="pageup" type="button" id="12" value="1" />
</inputConfig>
```

##### NES30 8Bitdo Gampead Joystick
```
<inputConfig type="joystick" deviceName="8Bitdo NES30 GamePad Joystick" deviceGUID="05000000202800000900000000010000">
	<input name="a" type="button" id="1" value="1" />
	<input name="b" type="button" id="4" value="1" />
	<input name="down" type="axis" id="1" value="1" />
	<input name="left" type="axis" id="0" value="-1" />
	<input name="pagedown" type="button" id="7" value="1" />
	<input name="pageup" type="button" id="6" value="1" />
	<input name="right" type="axis" id="0" value="1" />
	<input name="select" type="button" id="10" value="1" />
	<input name="start" type="button" id="11" value="1" />
	<input name="up" type="axis" id="1" value="-1" />
</inputConfig>
```
#### Data Files Location
Sample file configuration systems emulator definitions `~/.emulationstation/es_systems.cfg`
```
<?xml version="1.0" encoding="UTF-8"?>
<!-- This is the EmulationStation Systems configuration file.
All systems must be contained within the <systemList> tag.-->
<systemList>
   <system>
      <name>mame</name>
      <fullname>MAME</fullname>
      <path>/vemu/roms/mame</path>
      <extension>.zip .ZIP</extension>
      <command>advmame %BASENAME%</command>
      <platform>arcade</platform>
      <theme>mame</theme>
   </system>
   <system>
      <name>snes</name>
      <fullname>Super Nintendo</fullname>
      <path>/vemu/roms/snes</path>
      <extension>.smc .sfc .fig .swc .SMC .SFC .FIG .SWC</extension>
      <command>/vemu/pisnes/snes9x %ROM%</command>
      <platform>snes</platform>
      <theme>snes</theme>
   </system>
   <system>
      <name>nes</name>
      <fullname>Nintendo Entertainment System</fullname>
      <path>/vemu/roms/nes</path>
      <extension>.nes .NES</extension>
      <command>/vemu/fceux/fceux %ROM%</command>
      <platform>nes</platform>
      <theme>nes</theme>
   </system>
   <system>
      <name>sms</name>
      <fullname>Sega Master System / Mark III</fullname>
      <path>/vemu/roms/sms</path>
      <extension>.sms .SMS</extension>
      <command>/vemu/picodrive/PicoDrive_rpi2 %ROM%</command>
      <platform>mastersystem</platform>
      <theme>mastersystem</theme>
   </system>
   <system>
      <name>genesis</name>
      <fullname>Sega Mega Drive / Genesis</fullname>
      <path>/vemu/roms/genesis</path>
      <extension>.smd .SMD .bin .BIN .gen .GEN .md .MD .zip .ZIP</extension>
      <command>/vemu/picodrive/PicoDrive_rpi2 %ROM%</command>
      <platform>genesis,megadrive</platform>
      <theme>megadrive</theme>
   </system>
   <system>
      <name>ports</name>
      <fullname>Ports</fullname>
      <path>/vemu/roms/ports</path>
      <extension>.sh .SH</extension>
      <command>%ROM%</command>
      <platform>pc</platform>
      <theme>ports</theme>
   </system>
   <system>
      <name>scummvm</name>
      <fullname>ScummVM</fullname>
      <path>/vemu/roms/scummvm</path>
      <extension>.scm .SCM</extension>
      <command>/vemu/scummvm/scummvm --joystick -f -p/vemu/roms/scummvm/%BASENAME% %BASENAME%</command>
      <platform>pc</platform>
      <theme>scummvm</theme>
   </system>
</systemList>
```
#### Themes Selectors

You should use `/home/pi/.emulationstation/themes`. You may need to create the folder if it doesn’t exist already.
In EmulationStation, press Start, select UI Settings, then select the Theme Set you installed. Select Back and the new theme should load.

```
git clone https://github.com/RetroPie/es-theme-carbon.git
```
