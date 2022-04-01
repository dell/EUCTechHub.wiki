# Useful information & examples around Dell docks. 



## With Dell Command Monitor

| Dock data |	Dell Command Monitor mapping |
| ---------- | ---------- |
| Dock service tag 	| DCIM_Chassis::Tag |
| Dock FW package version | 	DCIM_Chassis::Version |
| Dock module type 	| DCIM_Chassis::Model |
| Dock marketing name 	| DCIM_Chassis::Name | 
| Dock module serial 	| DCIM_Chassis::SerialNumber | 

### Script to capture a Service Tag from a Dell Dock
_**Note: This example requires Dell Command Monitor**_

```
$DockTag = Get-CimInstance -Namespace root\dcim\sysman -ClassName DCIM_Chassis | Select-Object -Property Tag

Write-Output $DockTag[1]
```

### Script to capture Firmwareversion from a Dell Dock
_**Note: This example requires Dell Command Monitor**_

`Get-CimInstance -Namespace root\dcim\sysman -ClassName DCIM_Chassis | Select-Object -Property Version`




***

_**Author(s):**_

_Mesut Kaptanoglu_