# Basics
Here you will find all basics related to Dell Hardware & Modern Management with Microsoft Endpoint Manager and VMware Workspace ONE.

## Chassis Intrusion
Several Dell Commercial Clients have a chassis intrusion detection circuitry and logging capability that can be monitored via common systems management platforms. This supports early detection as soon as the chassis has been opened, typically the first sign of a physical attack.

NOTE: This feature is now also available for Latitude Notebooks (xx20 or 2021 Generation) and Dell Precision Workstation Notebooks

### BIOS Setup Overview
If a platform is supporting this feature, you will have a menu-item in BIOS as shown in the following picture:

WIN_20210813_14_46_48_Pro

There are 4 Settings for Chassis Intrusion in BIOS
Disabled: Chassis Intrusion is deactivated
Enabled: Chassis Intrusion is enabled and if an intrusion is detected it will report during POST
On-Silent: Chassis Intrusion is enabled and if an intrusion is detected it will not display information during POST, but it can be monitored remotely
Clear Intrusion Warning: This feature is only active, when Chassis Intrusion is detected
Code example 1 - Show current value of "ChasIntrusion":
Get-WmiObject -Namespace root/dcim/sysman/biosattributes -Class EnumerationAttribute | Where-Object {$_.AttributeName -eq "ChasIntrusion"} | select currentvalue

Code example 2 - Change from default setting (“SilentEnable”) to “Enabled”:
$Intrusion= Get-WMIObject -Namespace root/dcim/sysman/biosattributes -class BIOSAttributeInterface

$Intrusion.SetAttribute(0,0,0,"ChasIntrusion","Enabled")

### References
Dell Command Monitor DCIM_Chassis

Dell Command Monitor DCIM_BIOSEnumeration

Dell Command Monitor User’s Guide

Dell Latitude 5420 Service Manual – System setup options

Dell Agentless Client Manageability Technical Whitepaper