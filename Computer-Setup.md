> OS:	Ubuntu 22.04.3 LTS

Packages Installed:<br/>
```aprx```<br/>
<br/>
Configuration:<br/>
edit ```/etc/aprx.conf``` and put in your callsign, beacon, telemetry, etc. 

Notes about SSIDs:<br/>
-0 Your primary station usually fixed and message capable<br/>
-1 generic additional station, digi, mobile, wx, etc<br/>
-2 generic additional station, digi, mobile, wx, etc<br/>
-3 generic additional station, digi, mobile, wx, etc<br/>
-4 generic additional station, digi, mobile, wx, etc<br/>
-5 Other networks (Dstar, Iphones, Androids, Blackberry's etc)<br/>
-6 Special activity, Satellite ops, camping or 6 meters, etc<br/>
-7 walkie talkies, HT's or other human portable<br/>
-8 boats, sailboats, RV's or second main mobile<br/>
-9 Primary Mobile (usually message capable)<br/>
-10 internet, Igates, echolink, winlink, AVRS, APRN, etc<br/>
-11 balloons, aircraft, spacecraft, etc<br/>
-12 APRStt, DTMF, RFID, devices, one-way trackers*, etc<br/>
-13 Weather stations<br/>
-14 Truckers or generally full time drivers<br/>
-15 generic additional station, digi, mobile, wx, etc<br/><br/>

* One-way trackers should best use the -12 one-way SSID indicator<br/>
because the -9's usually mean a ham in full APRS communication<br/>
both message and voice.  The -9's can be contacted by APRS message<br/>
or by Voice on his frequency included in his beacon, or on Voice<br/>
Alert if he is in simplex range.  The -12's are just moving Icons<br/>
on the map and since they have no 2 way communication for ham radio<br/>
they are not generally of routine interest to other operators.<br/>

[http://www.aprs.org/aprs11/SSIDs.txt](http://www.aprs.org/aprs11/SSIDs.txt)