Located a [video](https://www.youtube.com/watch?v=5kPXg_Q0CxQ) on YouTube, showing how the radio is connected to expansion card.<br>

* Sources: [HAMTech RADIO SCANNER M0FXB & DRONE HOBBY](https://www.youtube.com/@HamTechRadioScannerDrones)

Computer: Raspberry Pi 4 B - 4 GB RAM<br>
OS: Rapsbian Lite Buster - ARM64

Computer Setup:
* ```sudo & apt-get -y update && sudo apt-get -y upgrade```<br>
* <s>```sudo apt-get -y install wsjtx fldigi flrig lightdm chirp```</s> - Dated Utils if using Raspbian 11. Better off compiling newer version of the software.
* ```sudo tasksel``` - Setup XFCE for display manager.<br>
*  ```sudo raspi-config```, get everything setup the way you need/want and expand the filesystem.<br>

*** Update Firmware ***<br>
Below: Instructions for compiling, but I had issues as it appears to want to make an AMD64 binary.<br>
*<s> ```sudo apt-get -y install golang upx-cli```<br></s>
*<s> ```mkdir -p ~/Downloads/ && cd ~/Downloads```<br></s>
*<s> ```git clone https://github.com/DaleFarnsworth/g90updatefw.git```<br></s>
*<s> ```cd g90updatefw/```<br></s>
*<s> ```make```</s><br>
You can find an ARM64 binary at https://www.farnsworth.org/dale/g90updatefw/downloads/linux/arm64/<br>
Xiegu firmware can be found on https://xiegu.eu/downloads/<br>
<pre>
daniel@raspberrypi:~/Downloads $ ./g90updatefw G90_DispUnit_Fw_V1.80.xgf /dev/serial/by-id/usb-FTDI_USB__-__Serial-if00-port0 
> g90updatefw version 1.5
> 1. Disconnect power cable from the radio.
> 2. Reconnect power cable to the radio.
> 3. Press the volume button and while holding it in,
> 4. Press the power button until the radio begins erasing the existing firmware.

> Waiting for 'Hit a key to abort' or '1.Update FW'...

[removed whitespace]

XG Bootloader(v2.0)
1.Update FW
2.Quit

> Waiting for 'Wait FW file'...

Erasing..100%
Wait FW file...
C

> Uploading 130256 bytes.
> ........................................
> ........................................
> ........................................
> ........
> Upload complete.

Complete!

Execute user code...
</pre>

*** INSTALL LIBHAM2 + FLDIGI + FLRIG ***<br>
* ```sudo apt-get install libfltk1.3-dev libjpeg62-turbo-dev libxft-dev libxinerama-dev libxcursor-dev libsndfile1-dev libsamplerate0-dev portaudio19-dev libusb-1.0-0-dev libpulse-dev libudev-dev texinfo```<br>
https://www.kk5jy.net/fldigi-build/

*** Compile WSJT-X 2.1.0 From Source ***<br><br>
This requires fortran compiler.<br>
* ```sudo apt-get install gfortran libfftw3-3 libfftw3-dev qttools5-dev-tools qttools5-dev```<br>
I read somewhere, can't remember where... that version <= 2.2.0 is preferred for Raspberry Pi because otherwise the decoding of CW sucks.<br>
https://sourceforge.net/projects/wsjt/files/wsjtx-2.1.0/<br>
Download the tarball; untar it.<br>
<pre>
cd wsjtx-2.1.0/
mkdir build
cd build/
cmake -DWSJT_SKIP_MANPAGES=ON -DWSJT_GENERATE_DOCS=OFF ../build
sudo cmake install
</pre>


CE-19 Expansion Card Wiring: (Screen shots from YouTube Video linked above)<br>
![image](https://github.com/n0fuq/n0fuq.github.io/assets/150860331/690f7bf4-4fdb-4b7a-9236-e7ad2035b9e6)
![image](https://github.com/n0fuq/n0fuq.github.io/assets/150860331/a57d080e-e884-46a3-8b60-158bc1037ccd)

flrig:<br>
![image](https://github.com/n0fuq/n0fuq.github.io/assets/150860331/47884057-9245-4f42-a963-c26316074f21)<br>
Configure the left side, then click Init.

Last Updated: Dec 29, 2023