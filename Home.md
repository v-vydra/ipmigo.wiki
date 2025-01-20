**This project is an fork of https://github.com/k-sone/ipmigo.**

# New functionality:

1. Fixed Wrong Command Code results codes and some weak warnings in original project  
2. Added new standard IPMI functionality:
  * Chassis power control
  * FRU Area/data processing (Internel,Board and Product) [ToDo: Chassis ans MultiRecord]
3. Added Wistron OEM OpenBMC IPMI commands for:
  * Access to I2C via IPMI  
  * FAN Speed Control
  * XCVR Port EEPROM Get/Set 
  * Firmware version retieval

# IPMI DOCs
[Platform Management FRU Information Storage Definition v1.0](https://www.intel.com/content/dam/www/public/us/en/documents/specification-updates/ipmi-platform-mgt-fru-info-storage-def-v1-0-rev-1-3-spec-update.pdf)  
[Intelligent Platform Management Interface Specification Second Generation v2.0](https://www.intel.la/content/dam/www/public/us/en/documents/specification-updates/ipmi-intelligent-platform-mgt-interface-spec-2nd-gen-v2-0-spec-update.pdf)  
[HPE IPMI Completion codes](https://support.hpe.com/hpesc/public/docDisplay?docId=a00018321en_us&page=GUID-D7147C7F-2016-0901-06CE-000000000722.html&docLocale=en_US)


# Status

_as of 2025-01-19 Work in progress, but I use it personally as it is now in git without any major issues_
