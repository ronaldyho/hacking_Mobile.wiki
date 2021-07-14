# Install OS image / Firmware 
Quick links to some of the tools necessary to reflash Android devices 

## DOWNLOAD the latest firmware
**Samsung**

Frija tool (WIN)     
https://forum.xda-developers.com/s10-plus/how-to/tool-frija-samsung-firmware-downloader-t3910594

https://updato.com

## SIDELOAD via tool 
**Samsung**

Odin tool     
https://odindownload.com/download/

## Understanding the Android builds
- Note that sometimes you might not be able to downgrade from a higher Android version to a lower one. One of the reasons may be that your current bootloader version is higher than your target's version. 

https://source.android.com/setup/start/build-numbers     

First letter --- release family, e.g. F is Froyo     
Second letter --- branch code that allows Google to identify the exact code branch that the build was made from, and R is by convention the primary release branch      
Third letter and the two numbers --- date code. The letter counts quarters, with A being Q1 2009. Therefore, F is Q2 2010. The two digits count days within the quarter, so F85 is June 24 2010.      
Last letter --- individual versions related to the same date code, sequentially starting with A; A is actually implicit and usually omitted for brevity.     



----

## Download IPSW for iOS 

Downloading the IPSW to be loaded via XCode (or iTunes)     
https://ipsw.dev/ios/14.x/

