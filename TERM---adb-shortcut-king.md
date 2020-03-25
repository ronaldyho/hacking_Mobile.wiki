
# Drozer & ADB

Getting list of apps     
`adb pm list packages` / `adb shell cmd package list packages`

Getting all the permission lists     
`adb shell cmd package list permission-groups`

`run app.package.shareduid -u 100XX`

Capture screenshot to local drive      
`adb exec-out screencap -p > screen.png`

Capture video (throttle bit rate)     
`adb shell screenrecord –bit-rate 12000000 /sdcard/screen.mp4`

# Retrieve manifest 

aapt (not xml output)     
`aapt l -a /path/to/agent.apk`

AXMLPrinter2     
`java -jar AXMLPrinter2.jar androidManifest.xml`

Drozer     
`run app.package.manifest com.mwr.dzz`


# Capture events 

`uiautomator events`