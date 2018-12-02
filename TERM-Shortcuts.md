
# Drozer & ADB

Getting list of apps 
`adb pm list packages` / `adb shell cmd package list packages`

Getting all the permission lists
`adb shell cmd package list permission-groups`

`run app.package.shareduid -u 100XX`