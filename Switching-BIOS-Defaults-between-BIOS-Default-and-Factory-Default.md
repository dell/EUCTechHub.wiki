# BIOS Defaults

Dell Devices have different BIOS defaults like Last Known Good, Factory Defaults, and BIOS Default.
If you want to compare your existing settings with defaults you need to make a decision first about which base you want to use, default you will get by WMI is the BIOS Defaults but this is not what you will see if you looking in BIOS after unpackaged a device.

This article descript how you can change the defaults.

Preparation:
- Install Dell Command Monitor


## How you can change the defaults which could be read by WMI

Save your existing values first:
Get-CimInstance -Namespace root/DCIM/SYSMAN -ClassName DCIM_BIOSService | Invoke-CimMethod -MethodName SaveBIOSDefaults -Arguments @{ConfigType=3} 

Load Factory Defaults:

Get-CimInstance -Namespace root/DCIM/SYSMAN -ClassName DCIM_BIOSService | Invoke-CimMethod -MethodName ResetBIOSDefaults -Arguments @{DefaultType=2}

#### Posible values of DefaultType
![image](https://user-images.githubusercontent.com/99394991/186843767-ce2ad40f-245a-426b-b045-4e54c13f192a.png)


Now you can check if it works:

Get-CimInstance -Namespace root/DCIM/SYSMAN -ClassName DCIM_biosenumeration > C:\mydownloads\Factorydefaults.txt

Move back to old default values:

Get-CimInstance -Namespace root/DCIM/SYSMAN -ClassName DCIM_BIOSService | Invoke-CimMethod -MethodName ResetBIOSDefaults -Arguments @{DefaultType=3}

Sample result:

You are can see now the CurrentValue shows differently.
![image](https://user-images.githubusercontent.com/99394991/186844100-7749bbf8-3111-4f6b-b45c-201a8e654bfb.png)


Please beware if you are using a BIOS Password you need to add // -Arguments @{DefaultType=2;AuthorizationToken="Your BIOS PW"} //


