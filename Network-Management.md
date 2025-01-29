## SNMP
* Simple Network Management Protocol
* Usually the least common denominator for Network Management
* Version 1 + 2 == not secure
* A community string is basically a password, sent in clear text and defaulted to "public", is used to access Read-Only resource
* version 3 Supports Encryption, but many legacy devices to not support v3

## Database Driven
* Three Components
> * Managed Device
> * SNMP Service/Agent (Runs on the Device)
> * Network Management System
* Management Information Base (MIB)
> * Contains a Hierarchical List of Object Identifiers (OIDs)
> * SNMP Compliant systems map OIDS to system parameters such that someone can Query the System Location OID on multiple devices and the device will know which data to return

## Ports and Protocols
* Example
> * pfSense supports SNMP
> * When enabled, it will listen for requests to port 161/UDP
> * An external system (typically a management system) will use an SNMP client to query fw01 for SNMP based information
> *This is a Client->Server Pull Method.  
> > * SNMP Get/Set Requests

## Traps
* An alternative is to set a condition on the SNMP enabled device, where when a certain threshold is reached (ex: CPU temperature)
> * The device will send an SNMP Trap to a management system listening on UDP/162 for a more proactive resposne
> * SNMP Trap/Inform

## Lab
* SNMP Agents
* Check DNS records if having issues with resolving hostname
* can install snmp service/tools through server manager "add roles and features"
* "sudo yum instal net-snmp-utils net-snmp" to install snmp on centos

### tcpdump
* may have to download first
* check dns if not downloading 
* many different command options, found on https://www.tcpdump.org/manpages/tcpdump.1.html 

### Allowing Service through a firewall
* "sudo firewall-cmd --zone=public --add-service=snmpd --permanent" to allow snmp service through firewall

### SNMP Syntax
* "snmpwalk -Os -c SYS265 -v2c web01-connor system" to get system info using snmp
