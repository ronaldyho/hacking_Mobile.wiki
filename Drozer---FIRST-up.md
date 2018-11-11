# Setup 
## ADB and Drozer
First, you need to set up a suitable port forward so that your PC can connect to a TCP socket opened by the Agent inside the emulator, or on the device.   
By default, drozer uses port 31415

`adb forward tcp:31415 tcp:31415`


Now, launch the Agent, select the “Embedded Server” option and tap “Enable” to start the server. You should see a notification that the server has started. 


Then on the PC, you can connect using the drozer command

`drozer console connect`

## Writing your own basic modules 
(see Custom Modules section)

Install   
dz> `module install mwrlabs.develop`

Setup local repo    
dz> `module repository create /path/to/repo`


# Custom Modules  
- Execute Java from Python

#### 1
Interactive mode    
dz> `run auxiliary.develop.interactive`

#### 2
Writing the script and putting it into the local repo  

dz> `module repository list`   
```
Local repositories:
  /home/tree/drozer
```

_The class getpackagefromuid is in a py file in the local repository_   
dz> `run app.package.getpackagefromuid 2000`   

#### Tip
Launch drozer with debug flag  
$ `drozer console connect --debug`  

