# Useful information & examples around Dell docks. 

## With Dell Command Monitor

### Script to capture a Service Tag from a Dell Dock
_**Note: This example requires Dell Command Monitor**_

`$DockTag = Get-CimInstance -Namespace root\dcim\sysman -ClassName DCIM_Chassis | Select-Object -Property Tag`´

`Write-Output $DockTag[1]`

### Script to capture Firmwareversion from a Dell Dock
_**Note: This example requires Dell Command Monitor**_

`Get-CimInstance -Namespace root\dcim\sysman -ClassName DCIM_Chassis | Select-Object -Property Version`

***

_**Author(s):**_

_Mesut Kaptanoglu_