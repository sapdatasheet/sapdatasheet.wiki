SUSE Linux Enterprise Server 11 SP1 for SAP ERP EhP7 Installation Guide

= Introduction =

This document describes how to install SUSE Linux Enterprise Server 11.

= Virtual Machine =
== VM Settings ==

# Change your BIOS settings, ensure the visualization is enabled.
# Download and install the latest version of Visual Box.
# Create an new VM with the following settings

* Disk Format - Use the .vmdk file format, split into 2GB files 
* RAM - 12GB, or based on your hardware
* Hard Drive - 1.5 TB, or based on your requirement
* CPU - 4, or based on your hardware. 
* Display Video Memory - 128 MB
* Share folder: temp to C:\temp

= SUSE Linux =
== SUSE Installation ==

* Partition
** Swap size 64 GB (2 times of RAM size)
** Root size 1.44 TB (all of the rest)

* See 
** SUSE document: [https://www.suse.com/documentation/sles_for_sap/]
** SUSE document: [https://www.suse.com/documentation/sles_for_sap/singlehtml/sles_for_sap_guide/sles_for_sap_guide.html]
** SAP Note: [https://service.sap.com/sap/support/notes/1597355]

* Software
** Make sure 'SAP Application Server Base' is installed
** Make sure 'C/C++' DEV tools are installed - used by VBoX Additional Package

== SUSE Configuration ==

* root
** password: 123456
* Homename and Domain Name
** sles11sap
** site
* Network configuration
** Firewall - Disabled
** VNC Remote Administration - Enabled
* Novell Customer Center
** Config later
* New Local User
** sles11sap / 123456

== SUSE Follow-up Activities ==

* Shutdown and backup the VM for future use
* Un-mount installation DVD  
* Install Guest Additions CD image...

== SUSE DNS ==

* Open the file /etc/resolv.conf, add the following line
<pre>
  nameserver 192.168.1.254
  nameserver 4.2.2.1
  nameserver 8.8.8.8
</pre>
** Where '192.168.1.254' is the DNS of the host computer
** The other 2 are verizon and google public dns

* Use the following command to enable Virtual Box dns
<pre>
  VBoxManage modifyvm "VM name" --natdnshostresolver1 on
</pre>
** [https://www.virtualbox.org/manual/ch09.html]

== SUSE Folders ==

* SUSE Linux folders looks like:
<pre>
 /
  - root
    - sapdvd/packge-names
  - usr
    - sap
      - SUM
      - trans/EPS/in
</pre>

= SAP Router =

* We need to register our SAP Router to SAP IT 
* To register the configuration with SAP, follow the instructions in SAP Note
** [https://service.sap.com/sap/support/notes/28976 | 28976] - Remote connection data sheet 
* to create a message with the necessary data so that 
* one of SAP’s external partner companies will assist.

* See
** [service.sap.com/saprouter]
