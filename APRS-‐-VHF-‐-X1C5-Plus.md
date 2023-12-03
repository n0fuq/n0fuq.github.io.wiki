Purchased an [X1C5 Plus](https://www.venus-itech.com/product/x1c5-plus-aprs-tracker/) (VHF model) Handheld APRS tracker with LCD screen. The manufacturer site clearly states that they do NOT have any distributors or resellers on Aliexpress, Ebay, or Amazon. I did look at the knockoff units on Aliexpress, but a big reason I went with the official manufacturer is that they state the units have USB-C and it was practically the same price as the unofficial units.<br>
<img src="https://github.com/n0fuq/n0fuq.github.io/assets/150860331/4378b546-a70f-4c02-8a4c-4f4f19ba7fdf" width="20%" height="20%" alt="stock X1C5 Plusimage"><br>

Order Date: Nov 14, 2023<br>
Received Date: Dec 1, 2023<br>

I've read [x1c3tool](https://github.com/Mihara/x1c3tool) can be used to interface with this radio from linux. Mihara also did an excellent job at creating [X1C3 APRS Tracker: The Missing Manual](https://github.com/Mihara/x1c3tool/blob/main/manual/manual.md). This is for the X1C5, but it appears to share many things with the X1C5 units.<br>

The unit arrived in a small package, with a USB-A to USB-C cable, the radio, a small antenna, and a sheet of paper with the URL to download the setup software, a link to the manual, and 1 screen shot of the software in action.<br>

Scans of the instructions received:
![image](https://github.com/n0fuq/n0fuq.github.io/assets/150860331/5ce24054-ca67-481e-a6d9-0fb12c190e1b)
![image](https://github.com/n0fuq/n0fuq.github.io/assets/150860331/81d162f3-9009-48c2-b8f5-35ef7799a9f6)


The .rar file uncompresses with a standalone .exe. I had to use a Windows computer to program the unit. (Side note: I was able to actually get the program to run with Wine on my Mac, however it does not seem to function.)<br>

Not much to the initial programming, here is a screen shot of my settings.<br>

Notes:<br>
I've had some issues with what appears like the unit is "freezing up". I reached out to the seller via e-mail and he told me to press the reset button; it inside the unit and not visible from the outside. If you take something small such as a toothpick, and place it inside the TTL EXT on the bottom of the unit, you can feel the "click" of the reset button being pressed. I've e-mailed him back asking for clarification as to what this button does; whether it is a "hard" (wipe the flash, go back to factory) or a "soft" (power cycle) reset. I'll update my notes once I hear back.
<pre>
SSID RECOMMENDATIONS:  It is very convenient to other mobile 
operators or others looking at callsigns flashing by, to be able to 
recognize some common applications at a glance.  Here are the 
recommendations for the 16 possible SSID's (the limit of 16 comes 
from the 4 bits available in the AX.25 protocol.  Note, The SSID of 
zero is dropped by most display applications.  So a callsign with no 
SSID has an SSID of 0.

-0 Your primary station usually fixed and message capable
-1 generic additional station, digi, mobile, wx, etc
-2 generic additional station, digi, mobile, wx, etc
-3 generic additional station, digi, mobile, wx, etc
-4 generic additional station, digi, mobile, wx, etc
-5 Other networks (Dstar, Iphones, Androids, Blackberry's etc)
-6 Special activity, Satellite ops, camping or 6 meters, etc
-7 walkie talkies, HT's or other human portable
-8 boats, sailboats, RV's or second main mobile
-9 Primary Mobile (usually message capable)
-10 internet, Igates, echolink, winlink, AVRS, APRN, etc
-11 balloons, aircraft, spacecraft, etc
-12 APRStt, DTMF, RFID, devices, one-way trackers*, etc
-13 Weather stations
-14 Truckers or generally full time drivers
-15 generic additional station, digi, mobile, wx, etc

* One-way trackers should best use the -12 one-way SSID indicator
because the -9's usually mean a ham in full APRS communication
both message and voice.  The -9's can be contacted by APRS message
or by Voice on his frequency included in his beacon, or on Voice
Alert if he is in simplex range.  The -12's are just moving Icons
on the map and since they have no 2 way communication for ham radio
they are not generally of routine interest to other operators.</pre>
Source - <a href="http://www.aprs.org/aprs11/SSIDs.txt">http://www.aprs.org/aprs11/SSIDs.txt</a><br>

Last Updated: Dec 3, 2023