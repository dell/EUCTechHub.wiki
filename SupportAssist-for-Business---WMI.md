A short introduction into Dell SupportAssist WMI capabilities that can be used for sensors with VMware Workspace ONE and other use cases. 

# Overview
You can get information about the state of each system where SupportAssist is deployed by using Windows Management Instrumentation (WMI) classes. The namespace to access the SupportAssist profiles and classes is root\supportassist. The information that are exposed by WMI classes is as follows:

* Registration status
* Support request details
* Alert details
* Configuration and entitlement details


## SupportAssist WMI Classes

**DSA_RegistrationInformation**
* > InstanceID
* > IsRegistrationDone
* > RegistrationTime

**DSA_CaseInformation**
* > InstanceID
* > CaseID
* > Description
* > Type (0 = any other support request; 1= get support from Dell; 2 = parts dispatch)
* > Status (1= support request has been submitted; 4= support request is in progress…)
* > CaseCreationTime
* > AlertDetails

**DSA_AlertInformation**
* > InstanceID
* > TrapID
* > EventID
* > AlertDecription
* > AlertTime

**DSA_SystemInformation**
* > Name
* > IsConfigurationSet
* > Entitlement (e.g. 1 = Basic Support, 2 = ProSupport, 3= ProSupportPlus, 6= ProSupport Flex for Client)
* > EntitlementExpiryDate
* > Version (DSA version)

# Examples
## WMI Classname DSA_RegistrationInformation
![image](https://user-images.githubusercontent.com/99353146/156343808-1d48d585-4514-4b3e-a578-9487a8bacd7a.png)

## WMI Classname DSA_AlertInformation
![image](https://user-images.githubusercontent.com/99353146/156343953-0a12b294-a18c-441c-abab-bdedc4454bf3.png)

## WMI Classname DSA_SystemInformation
![image](https://user-images.githubusercontent.com/99353146/156344054-b995ad8a-6553-45c0-9f53-a7cc33cb64d5.png)

## WMI Classname DSA SystemInformation
Query Entitlement of DSA_SystemInformation with ProSupport
![image](https://user-images.githubusercontent.com/99353146/156344358-e2dcd465-bbf0-4a55-bd1b-d45d9fae2f7d.png)

Documentation for translating Entitlement results:
![image](https://user-images.githubusercontent.com/99353146/156344446-ab56ff3a-291c-45c9-baf4-a74adfd1341a.png)

# Using results as a sensor with VMware Workspace ONE
![image](https://user-images.githubusercontent.com/99353146/156345224-0c6ed4f9-73a7-4ce0-b00f-256a8361341b.png)


***

_**Author(s):**_

_Mesut Kaptanoğlu_

