# Welcome to the AMVR wiki!
AMVR stands for Airfield Magaer's Virtual Radar, receiving both Flarm as well as ADS-B targets. It is primarily aimed at gathering information about air traffic for the airfield manager on the ground. Also, some more information is gathered, with the wind measure as the most important one. Most effort was spent for realizing true network-independent operation. However, network ressources are integrated as well.

From the beginning, the project was aimed at a fully functional radar receiver in mobile operation. So one could use the receiver part as a situation awareness tool in flight with outstanding performance compared to true Flarm devices.

On the ground one might set up an AMVR without local receivers, pulling data from remote receivers or the OGN servers as well. To start with reading, consult page [Requirements](https://github.com/rueckwaertsflieger/AMVR/wiki/Requirements)

To the right you find articles to all subprojects underlying the AMVR's components.  Underneath you find a collection of related projects and software sources, with VFR-B as the heart of the system. 
*** 
news   
2017 06 20: Core VFR-B release 2.1.0, now realized all functionality needed  
2017 06 09: Subsystem VFR-B functionality updated  
2017 04 07: Subsystem 1-button-shutdown plus access point subpage added.  
2016 05 02: Screenshot AMVR Basic added.  
2016 04 29: Subsystem RF frontend page added.  
2016 04 28: Introduction plus rough system description on subsystem pages ready.  

Subsystem implementation articles to follow. If you can't wait for the documentation release, send an email for getting a non finished setup guide.
***
![](https://github.com/rueckwaertsflieger/AMVR/blob/master/images/Screenshot_2016-05-01-12-14-02.png)

***
A screenshot of the AMVR Basic. It is XCSoar 7preview configured to show no terrain, no topography, just airspaces. The wind arrow on the map as well as the values to the right are measures from a local wind probe, outputting NMEA sentences. The own position in midst of the map is derived from a statically input position. The blue arrows depict Flarm as well as ADS-B targets. All of them are received, decoded and processed by SDR receivers and VFR-B. The UTC is fed by a local GPS receiver or remote NTP servers.


## Links to related projects

[Virtual Flight Radar Backend](https://github.com/Jarthianur/VirtualFlightRadar-Backend) Binary available.   

[OGN software install guide](http://wiki.glidernet.org/wiki:manual-installation-guide#toc2) Binaries available.  
[OGN receiver and install guide](http://download.glidernet.org/)  

[ADS-B receiver Dump1090 mutability](https://github.com/mutability/dump1090) Binaries available.  
[Dump1090 mutability make for Dummys](http://blog.wenzlaff.de/?p=6835) To get the latest stuff.   
[ADS-B receiver ModeSDeco2](http://xdeco.org/?page_id=30) Binaries only.
 
[RTL SDR driver binaries](https://github.com/steve-m/librtlsdr/releases)   

[RF frontend components](http://lna4all.blogspot.de/)

