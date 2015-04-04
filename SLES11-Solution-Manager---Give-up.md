Solution Manager Guide - give up

= Introduction =

== Why we need Solution Manager ==

* We have to install SAP Solution Manager, because apply patch need it.
** A Stack XML is needed
<blockquote><poem>
 * The installation of SCMUI rel. 713 must be configured with a Stack XML
 * The installation of SCM_BASIS rel. 713 must be configured with a Stack XML
 * The installation of SCMAPO rel. 713 must be configured with a Stack XML
</poem></blockquote>
** Calculate package dependency need it
<blockquote><poem>
* OCS package SAPK-200AGINISPRAXT does not match the current software component vector
</poem></blockquote>


== VM Limitations ==

* We will install SolMan into the same VM of ERP EhP7
* Due to network limitations of Virtual Box
** NAT Network - In this case, host cannot access VM
*** [https://www.virtualbox.org/manual/ch06.html#network_nat_service]
*** [http://unix.stackexchange.com/questions/12885/]
** Bridged networking - Do not support Wireless
*** [https://www.virtualbox.org/manual/ch06.html#network_bridged]

Note
* Visual Box is a free software
* VMWare is paid software with the capability to connect 2 VMs

= Sol Man Installation =

* Similar as EhP7, with the following differences:

* DB2 Ports
|| Type  || Subtype || Old || New ||
|| Database Access || Database Communication Port || 5912 ||  15912 ||
|| Communication Between Partitions || First Port || 5914 ||  15914 ||
|| same as above                    || Last Port  || 5917 ||  15917 ||

* Local SLD
||  Type  || Value || Password ||
|| Object Server Name || sles1sapsm1 || - ||
|| SLD Data Supplier User || SLDDSUSER   || qwerty123456 || 
|| SLD ABAP API User      || SLDAPIUSER  || qwerty123456 ||


= Server Settings =

== Profiles ==

* Change Default Client in Default profile
<blockquote><poem>
 001 --> 000
</poem></blockquote>

* Work Processes
|| Type        || Old ||  New ||
|| Dialog      ||  10 ||   40 ||
|| Update (V1) ||   1 ||    5 || 
|| Update (V2) ||   1 ||    5 ||
|| Enqueue     ||   0 ||   -- ||
|| Background  ||   3 ||   20 ||
|| Spool       ||   1 ||   -- ||

* Buffer size
|| Type               || Old (KB)  ||   New     ||      New 2 ||
|| ABAP Programs      ||   300,000 ||   750,000 ||  1,500,000 ||
|| Nametab            ||   357,522 ||   715,044 ||         -- ||
|| Generic key tables ||    29,297 ||        -- ||    256,000 ||
|| Single key tables  ||    10,000 ||        -- ||         -- ||
|| CUA Information    ||     3,000 ||        -- ||         -- ||
|| Screens            ||     4,297 ||        -- ||         -- ||


== Web Dynpro ==

* VM - Port forwarding for port 8002
* SICF - Enable web services
* SMICM - Set Max session length from 60 to 3600 seconds
** Since the activate time is longer than 60 seconds

== RZ10 ==

|| Parameter           || Old value ||  New Value    ||
|| rsdb/obj/buffersize || Default   ||  1,048,576 KB ||


= Solution Manager =

== SOLMAN_SETUP ==

* SOLMAN_SETUP - Initial Basic Settings Configuration 
* Web Dynpro do not support Windows 8.1 IE11, use FireFox instead

* System Preparation
** SNOTE need SAP IT opens a port for the SAP router, via create support ticket
** SLD: Setup local SLD
*** In the pop-up window, use server IP, do not use host name to run J2EE Engine

* Basic Configuration
** [http://wiki.scn.sap.com/wiki/pages/viewpage.action?pageId=180159130]
** [http://wiki.scn.sap.com/wiki/display/SM/Maintenance+Optimizer]
** [http://wiki.scn.sap.com/wiki/display/SMSETUP/Home]
** SAP OSS Connection - OSS1
** [http://scn.sap.com/thread/1749739]

* SM_WORKCENTER - Solution Manager: Work Centers URL 
** You are not assigned to a work center
** [http://scn.sap.com/thread/2039512]

== Add System AS1 to SLD (non-ABAP) ==

* Logon as user as1adm
* change the directory to 
<blockquote><poem>
/usr/sap/< SAP SID>/SYS /global
</poem></blockquote>
* Run command
<blockquote><poem>
sles11sap:as1adm 97> sldreg -configure slddest.cfg -usekeyfile
</poem></blockquote>
** Result is
<blockquote><poem>
Mon Nov 17 22:23:16 2014 SLD Registration Program [7.40.0]  (Nov 23 2013) [Unicode]

Use configuration file 'slddest.cfg' for output!
Please specify the HTTP connect information: [User, Password, Host, Port, HTTP/HTTPS]
User Name       : SOLMAN_ADMIN
Password        : ************
Verify Password : ************
Server Host     : 127.0.0.1
Port [80,443,1024..65535]: 8002
Use HTTPS? (y/n): n

===================
Entered Information
===================
User:   SOLMAN_ADMIN
Passwd: (secret)
Host:   127.0.0.1
Port:   8002
HTTPS:  n
===================

Write this information to secure file 'slddest.cfg' and generate key file 'slddest.cfg.key'? [y=yes/n=no/q=quit] y
Mon Nov 17 22:23:44 2014 Renamed file 'slddest.cfg' to 'slddest.cfg.20141117222344'
Mon Nov 17 22:23:44 2014 Renamed file 'slddest.cfg.key' to 'slddest.cfg.key.20141117222344'
Mon Nov 17 22:23:44 2014 Writing data to encrypted file 'slddest.cfg'
Mon Nov 17 22:23:44 2014 Data written to secured data file 'slddest.cfg'
Mon Nov 17 22:23:44 2014 Data written to key file 'slddest.cfg.key'
Mon Nov 17 22:23:44 2014 Using destination file 'slddest.cfg'.
Mon Nov 17 22:23:44 2014 Use binary key file 'slddest.cfg.key' for data decryption
Mon Nov 17 22:23:44 2014 Use encryted destination file 'slddest.cfg' as data source
Mon Nov 17 22:23:44 2014 Configuration data successfully stored in file: slddest.cfg
Mon Nov 17 22:23:44 2014 Key file stored in file: slddest.cfg.key
</poem></blockquote>

* Log on as root
* Copy the files slddest.cfg slddest.cfg.key to sles11sap:/usr/sap/hostctrl/exe
* Change mode to 777
<blockquote><poem>
sles11sap:/usr/sap/hostctrl/exe # chmod 777 slddest.cfg
sles11sap:/usr/sap/hostctrl/exe # chmod 777 slddest.cfg.key
</poem></blockquote>

* Logon as as1adm
* Run command 
<blockquote><poem>
 sles11sap:as1adm 109> saposcol -b | sldreg -connectfile slddest.cfg -stdin
</poem></blockquote>
** The result
<blockquote><poem>
22:25:36 17.11.2014     LOG: Using PerfDir (DIR_PERF) = /usr/sap/tmp
Mon Nov 17 22:25:36 2014 SLD Registration Program [7.40.0]  (Nov 23 2013) [Unicode]
Mon Nov 17 22:25:36 2014 No XML data input file set. Will read input data from standard input.
22:25:36 17.11.2014 WARNING: Unable to resolve hostname for address 127.0.0.2 

Mon Nov 17 22:25:37 2014 Parsing XML document.
Mon Nov 17 22:25:37 2014 Supplier Name: ComputerSystem
Mon Nov 17 22:25:37 2014 Supplier Version: 1.0
Mon Nov 17 22:25:37 2014 Supplier Vendor: 
Mon Nov 17 22:25:37 2014 CIM Model Version: 1.3.21
Mon Nov 17 22:25:37 2014 Using destination file 'slddest.cfg'.
Mon Nov 17 22:25:37 2014 Use binary key file 'slddest.cfg.key' for data decryption
Mon Nov 17 22:25:37 2014 Use encryted destination file 'slddest.cfg' as data source
Mon Nov 17 22:25:37 2014 HTTP trace: false
Mon Nov 17 22:25:37 2014 Data trace: false
Mon Nov 17 22:25:37 2014 Using destination file 'slddest.cfg'.
Mon Nov 17 22:25:37 2014 Use binary key file 'slddest.cfg.key' for data decryption
Mon Nov 17 22:25:37 2014 Use encryted destination file 'slddest.cfg' as data source
Mon Nov 17 22:25:37 2014 ******************************
Mon Nov 17 22:25:37 2014 *** Start SLD Registration ***
Mon Nov 17 22:25:37 2014 ******************************
Mon Nov 17 22:25:37 2014 HTTP open timeout     = 420 sec
Mon Nov 17 22:25:37 2014 HTTP send timeout     = 420 sec
Mon Nov 17 22:25:37 2014 HTTP response timeout = 420 sec
Mon Nov 17 22:25:37 2014 Used URL: http://127.0.0.1:8002/sld/ds
Mon Nov 17 22:25:37 2014 HTTP open status: true - NI RC=0
Mon Nov 17 22:25:37 2014 HTTP send successful.
Mon Nov 17 22:25:37 2014 Return code: 200 --- Return message: (OK)
Mon Nov 17 22:25:37 2014 HTTP response: Success. HTTP status code: 200
Mon Nov 17 22:25:37 2014 ****************************
Mon Nov 17 22:25:37 2014 *** End SLD Registration ***
Mon Nov 17 22:25:37 2014 ****************************
Mon Nov 17 22:25:37 2014 Data send status: true
</poem></blockquote>

* Good guide [http://scn.sap.com/thread/3373630]
* [http://help.sap.com/saphelp_nw73/helpdata/en/48/b681e196655295e10000000a42189b/content.htm]

== Add System AS1 to SLD (ABAP) ==

* Check SLD Server Settings
** [http://127.0.0.1:8002/webdynpro/dispatcher/sap.com/tc~sld~wd~main/Main]
** Administration --> Profile --> Data Supplier
*** GatewayHost = sles11sap (in our example)
*** GatewayService = sapgw02 (in our example)
* Push data to SLD in AS1
** SLDAPICUST - SLD API Customizing 
** SLDCHECK - Test SLD Connection 
** RZ70 - SLD Administration 
*** Use the same GatewayHost and GatewayService as above


* [http://scn.sap.com/thread/1469646]

== Re-sync from SLD ==

* Resynchronize Technical System Information from SLD
** Program RLMDB_SYNC_TECHNICAL_SYSTEM

*  [https://help.sap.com/saphelp_sm71_sp08/helpdata/en/f6/a41e0402664451b9c4640ff4513527/content.htm]
