= Prepare Data for TSTCP-PARAM =

Meanings of of ABAP Transaction Parameter (TSTCP-PARAM):

== Examples ==

||  Type  || Example TCode || Example Value ||
|| {{{/*SM30}}} || AD3P         || {{{/*SM30 VIEWNAME=V_AD03PHP;UPDATE=X;  }}} ||
|| {{{/*SM31}}} || ADS2KIP_PROF || {{{/*SM31 VIEWNAME=VADSPC_USR_PROF;UPDATE=X;}}} ||
|| {{{/*SM34}}} || ACLA  || {{{/*SM34 VCLDIR-VCLNAME=ARCH_CLASS;UPDATE=X;}}}||
|| {{{/*Other}}} || CN81  || {{{/*SARA ARCH_TXT-OBJECT=PS_PROJECT;RADIO_FIRST=X;}}}||
|| /Nxxxx       ||  FBCJC6      || /NSNUM TNRO-OBJECT=CAJO_DOC3  ||
|| CLASS        || UDM_SPECIALIST || CLASS=CL_UDM_WL_CONTROLLERMETHOD=SHOW_WL ||
|| CLASS        || VA13         || CLASS=METHOD= ||
|| @@           || FB50L        || @@FB50 FB50_L ||
|| @            || T108         || @MC94 T108-VAR1 ||
|| PROGRAM      || KEHC || PROGRAM=SAPLKE_HDB_TKEHACCCLASS=LCL_MAINMETHOD=RUN ||


Notes

 * SM30 - Call View Maintenance 
 * SM31 - Call View Maintenance Like SM30 
 * SM34 - Viewcluster maintenance call 

== Conclusions ==

 * {{{ /* }}} and {{{ /N }}} are the same: tcode para=value;para=value
  * While {{{ /N }}} may has a module pool in the *progname* field
 * @@ and @ are the same: tcode variant
 * CLASS=...METHOD=...
 * PROGRAM=...CLASS=...METHOD=...
 * Others
  * para=value;para=value
  * variant

= TCode Relationship Analytics =

Relation Types to Another Transaction Code

 * Name is in the same pattern
  * Examples: SE11, SE12, SE13
 * Name with OLD
  * Examples: BD55, BD55OLD
 * TCodes with the same Package
 * TCodes with the same Application Component
 * TCodes with the same Program name
 * TCodes with the same called transaction codes
 * TCodes with the same called class

Relation Types to Other Objects

 * TCode called a view
 * TCode called a view cluster