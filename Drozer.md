# Setup 

First, you need to set up a suitable port forward so that your PC can connect to a TCP socket opened by the Agent inside the emulator, or on the device.   
By default, drozer uses port 31415

`adb forward tcp:31415 tcp:31415`


Now, launch the Agent, select the “Embedded Server” option and tap “Enable” to start the server. You should see a notification that the server has started. 


Then on the PC, you can connect using the drozer command

`drozer console connect`

