Located a [video](https://www.youtube.com/watch?v=5kPXg_Q0CxQ) on YouTube, showing how the radio is connected to expansion card.<br>

* Sources: [HAMTech RADIO SCANNER M0FXB & DRONE HOBBY](https://www.youtube.com/@HamTechRadioScannerDrones)

Computer: Raspberry Pi 4 B - 4 GB RAM<br>
OS: Rapsbian Lite Buster - ARM64

Computer Setup:
1) ```sudo raspi-config```, get everything setup the way you need/want and expand the filesystem. Reboot.<br>
2) ```sudo apt-get -y install wsjtx fldigi flrig lightdm chirp```<br>
3) ```sudo tasksel``` - Setup XFCE for display manager.<br>
4) ```sudo raspbi-config``` - Setup user/desktop auto login. setup VNCserver, and set VNC resolution.<br>
5) ```sudo reboot``` - Have to reboot one final time, at this point the desktop should come up with VNC on boot and you can VNC into the computer.<br>

Updating WSJTX from source - (Version 2.0.0 comes with Raspbian repository, now it's at 2.5.0+:<br>
1) ```sudo apt-get -y remove wsjtx```<br>
2) https://sourceforge.net/projects/wsjt/files/ - Download latest ARM64 dpkg that you want<br>
3) ```sudo dpkg -i (WSJTX-ver-downloaded.dpkg)``` - File name will differ varying on what version was downloaded.


CE-19 Expansion Card Wiring: (Screen shots from YouTube Video linked above)<br>
![image](https://github.com/n0fuq/n0fuq.github.io/assets/150860331/690f7bf4-4fdb-4b7a-9236-e7ad2035b9e6)
![image](https://github.com/n0fuq/n0fuq.github.io/assets/150860331/a57d080e-e884-46a3-8b60-158bc1037ccd)

flrig:<br>
![image](https://github.com/n0fuq/n0fuq.github.io/assets/150860331/47884057-9245-4f42-a963-c26316074f21)<br>
Configure the left side, then click Init.

Last Updated: Dec 28, 2023