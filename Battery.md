# Overview
## Test Script for VMware Workspace ONE
[ws1_sensor_battery_health_v1_0_0.ps1](https://github.com/dell/EUCTechHub/blob/main/Scripts/Workspace%20ONE/Dell%20Tools/Dell%20Command%20Monitor/ws1_sensor_battery_health_v1_0_0.ps1)

## Partnumber
_**Note: This example is for Latitude notebooks only**_

Determine the part number of a notebook battery. 

_**Through WMI:**_

```
$PNWMI = Get-CimInstance -ClassName Win32_Battery | select -ExpandProperty Name`

Write-Host $PNWMI.Substring(5,5)

```

![WMI_Battery](https://user-images.githubusercontent.com/99353146/161080877-cd251038-8b86-4210-8bf2-0af3dd5e38a5.PNG)

_**Example with Dell Command Monitor:**_

```

xyz


```

## PPID
_**Note: This example is for Latitude notebooks only and requires Dell Command Monitor**_

PPID (Piece Part Identification) numbers are affixed to specific Dell parts as a means to identify and or track individual components.
Beside the part number it also contains that can be used for several scenarios. 

`Get-CimInstance -Namespace root\dcim\sysman -ClassName DCIM_Battery | select -ExpandProperty IdentifyingDescriptions`

<img width="960" alt="batteryPPID2" src="https://user-images.githubusercontent.com/99353146/161079558-3e42be93-7be0-4eff-8e66-e0ff77eecad6.PNG">

***

_**Author(s):**_

_Mesut Kaptanoglu_


