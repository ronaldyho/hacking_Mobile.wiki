# Intent 
An **Intent** is a defined object used for messaging that is created an communicated to an intended application component.  

Think of it as an intention to perform an action.  
An **Intent** is basically a message to say you did or want something to happen. 
Depending on the intent, apps or the OS might be listening for it and will react accordingly. 
Think of it as a blast email to a bunch of friends, in which you tell your friend John to do something,
or to friends who can do X ("intent filters"), to do X. 
The other folks will ignore the email, but John (or friends who can do X) will react to it.

## Exe

The following sends an intent to launch a webpage (data-uri)  
dz>
`run app.activity.start --action android.intent.action.VIEW --data-uri http://www.google.com`

By adding the flag component, we can choose the app to execute our intent  
dz>
`run app.activity.start --action android.intent.action.VIEW --data-uri http://www.google.com --component com.android.browser`

The following will show a list of system settings content provider from Drozer, that can be queried from any application  

dz>
`run app.provider.query content://settings/system`

