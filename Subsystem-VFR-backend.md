# VFR-B Virtual Flight Radar Backend
The Virtual Flight Radar Backend is a core software subsystem for transcoding data feeds and computing additional data. From the start, transcoding and merging of Flarm and an ADS-B objects for display in XCSoar has been realized.

## VFR-B Basic
The basic backend provides all the functionalitiy for displaying radar targets with XCSoar. The first beta arrived at 1st, May 2016. The second release occured on 4th, April 2017.

* Read SBS messages from SDR ADS-B receiver, typically on TCP port 30003.
* Read APRS messages from APRSC server and SDR OGN/Flarm receiver respectively, typically on TCP port 14580.
* Read SBS and APRS messages from remote receivers and central servers.
* Read absolute atmospheric pressure from sensor or remote weather station.
* Shifting ADS-B pressure height concerning live atmospheric pressure in order to correlate GPS height and pressure altitudes.
* Filtering duplicate position reports in case of target is broadcasting via both, transponder and Flarm.
* Creating Flarm NMEA sentences $PFLAU and $PFLAA for output to XCSoar via TCP port.
* Reading GPS height from live GPS reception.
* Creating GPS sentence $GPRMC from static position or live reception.
* Reading wind data from a remote Sensor.

## VFR-B Pro
Expected in spring 2018, the pro backend system will provide additional functionality for estimating the POA - Probability Of Arrival - of flight targets surrounding the airfield. The POA follows three criteria for estimating the time, an aircraft approaching probably will need to reach at the airfield. For not using static data from manual configuration, GPS data and atmospheric pressure will be read from live feeds for the ease of operation and precise calculation of the POA.  Reading an actual position from a live feed the VFR-B might evolve as a tool for use in-air as well with the latter not being a design target.

The POA is based on the three following criteria:

* Course will intersect with a cylinder around the airfield's position, Course Of Arrival: COA
* The Height Of Arrival HOA will be lower than the top of the cylinder around the airfield's reference point.
* Time Of Arrival TOA within the airfield cylinder is expected in less than 120 / 60 / 20 / 10 sec.

Thus, the proximity to the airfield is expressed in time needed to enter the airfield's sector.  As a visualization the elements from known warning levels of a Flarm based collision warning in XCSoar are used.  Unfortunately do all SDR ADS-B receiver provide pressure height of received aircrafts whereas OGN receivers output GPS height.  In order to do precision HOA calculations, both the actual GPS height as well as local pressure height are needed. For providing the functionality, the VFR-B pro does the following additional to the basic system:

* Interpolation of target courses expected, when reception lacks temporarily.
* Computing missing values in radar reception position reports: track, speed over ground, vertical rate.
* Computing the three values COA, HOA, and TOA.
* Generating warning levels corresponding to time to TOA less than given thresholds.



The VFR-B is hosted on GitHub https://github.com/Jarthianur/VFR-Backend

