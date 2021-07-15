# Install OS image / Firmware 
Quick links to some of the tools necessary to reflash Android devices 

## DOWNLOAD the latest firmware
**Samsung**

Frija tool (WIN)     
https://forum.xda-developers.com/s10-plus/how-to/tool-frija-samsung-firmware-downloader-t3910594

https://updato.com

**MediaTek**     
https://spflashtools.com/      

## SIDELOAD via tool 
**Samsung**

Odin tool     
https://odindownload.com/download/

## Understanding the Android builds
### Breaking down the build numbers:
https://source.android.com/setup/start/build-numbers     

PVBB.YYMMDD.bbb[.Cn]
- P represents the first letter of the codename of the platform release, for example, O is Oreo.
- V represents a supported vertical. By convention, P represents the primary platform branch.
- BB is an alphanumeric code that allows Google to identify the exact code branch the build was made from.
- YYMMDD identifies the date when the release is branched from or synced with the development branch. It's not always the exact date at which a build was made as it's common for minor variations added to an existing build to re-use the same date code as the existing build.
- bbb identifies individual versions related to the same date code, sequentially starting with 001.
- Cn is an optional, alphanumeric that identifies a hotfix on top of an existing PVBB.YYMMDD.bbb build, starting from A1.

AP - Application Processor or PDA
CP - Core Processor / Modem 
BL - Bootloader 
PIT - Partition information table 
CSC - Consumer Software Customization
USERDATA - is where all the Carrier customizations are 

### Note that sometimes you might not be able to downgrade from a higher Android version to a lower one. One of the reasons may be that your current bootloader version is higher than your target's version. 

https://forum.xda-developers.com/t/g960u-and-g960u1-firmware-links-here.3763388/

... Manually flashing via Odin, is designed for someone who:
- want to manually update to a newer version of U firmware on their U device, either because they don't want to wait for their carrier's OTA or because OTAs aren't working on their device, or a different carrier got a new feature/patch before they did
- want to flash U1 firmware to their U device
- want to convert from U1 firmware to carrier U firmware
- want to convert from one carrier's U firmware (with all apps and bloatware) to a different carrier's U firmware (with all apps and bloatware)




----

## Download IPSW for iOS 

Downloading the IPSW to be loaded via XCode (or iTunes)     
https://ipsw.dev/ios/14.x/

