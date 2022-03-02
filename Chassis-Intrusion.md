Several Dell Commercial Clients have a chassis intrusion detection circuitry and logging capability that can be monitored via common systems management platforms. This supports early detection as soon as the chassis has been opened, typically the first sign of a physical attack.

**NOTE: This feature is now also available for Latitude Notebooks (xx20 or 2021 Generation) and Dell Precision Workstation Notebooks**


## BIOS Setup Overview
If a platform is supporting this feature, you will have a menu-item in BIOS as shown in the following picture: 

![WIN_20210813_14_46_48_Pro](https://user-images.githubusercontent.com/99353146/156333347-f3903257-0e2d-4077-bed6-30a756a89a2a.jpg)

As you can see from picture above there are 4 Settings for Chassis Intrusion in BIOS:

> * **Disabled:** Chassis Intrusion is deactivated
> * **Enabled:** Chassis Intrusion is enabled and if an intrusion is detected it will report during POST
> * **On-Silent:** Chassis Intrusion is enabled and if an intrusion is detected it will not display information during POST, but it can be monitored remotely
> * **Clear Intrusion Warning:** This feature is only active, when Chassis Intrusion is detected



## Example 1 - Show current value of "ChasIntrusion":
_**Note: This example is leveraging direct WMI capabilities**_

`Get-WmiObject -Namespace root/dcim/sysman/biosattributes -Class EnumerationAttribute | Where-Object {$_.AttributeName -eq "ChasIntrusion"} | select currentvalue`

## Example 2 - Change from default setting (“SilentEnable”) to “Enabled”: 
_**Note: This example is leveraging direct WMI capabilities**_

`$Intrusion= Get-WMIObject -Namespace root/dcim/sysman/biosattributes -class BIOSAttributeInterface`

`$Intrusion.SetAttribute(0,0,0,"ChasIntrusion","Enabled")`

## Example 3 - Reset a device with Chassis Intrusion (from "Tripped" to "Door closed")
_**Note: This example is leveraging direct WMI capabilities**_
As you can see from picture below, the device door was opened and closed. Thus status of Chassis Intrusion (CurrentValue) is 1 (Tripped). With the next line of code, leveraging value "4" (Trip reset) it will be reset to value "3" (Door closed). Now the system is able to detect the next chassis intrusion. 

![image](https://user-images.githubusercontent.com/99353146/156352764-b1b681ea-eba9-49ec-b71a-4b00dde3ba75.png)


## References

[Dell Command Monitor DCIM_Chassis](https://www.dell.com/support/manuals/en-us/command-monitor/dellcommandmonitor-105-rg/dcim_chassis?guid=guid-1acd0aef-1e0a-4626-947f-aeba96641a8a&lang=en-us )

[Dell Command Monitor DCIM_BIOSEnumeration](https://www.dell.com/support/manuals/en-us/command-monitor/dellcommandmonitor-105-rg/dcim_biosenumeration?guid=guid-f6a81024-dc90-4661-a1a6-f43cd5acc2ba&lang=en-us )

[Dell Command Monitor User’s Guide](https://www.dell.com/support/manuals/en-us/command-monitor/dellcommandmonitor-ug-10.5/setting-bios-attributes-in-a-system-running-windows-using-powershell-commands?guid=guid-bd15db74-ee2e-4fef-8439-2d3d40678436&lang=en-us)

[Dell Latitude 5420 Service Manual – System setup options](https://www.dell.com/support/manuals/en-us/latitude-5420-laptop/5420_sp14_sm/system-setup-options?guid=guid-421a62da-c2c6-4331-b055-f43a7d985211&lang=en-us )

[Dell Agentless Client Manageability Technical Whitepaper](https://downloads.dell.com/manuals/common/dell-agentless-client-manageability.pdf) (aka Direct WMI Capabilities)

***

_**Author(s):**_

_Mesut Kaptanoglu_

