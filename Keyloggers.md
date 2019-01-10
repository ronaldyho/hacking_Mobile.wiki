Networking 
----
Most keyboard applications come with autocomplete, and autocomplete (on most solutions) include sending of keystrokes over the internet. This activity can be easily logged/captured and frequently sent/received unencrypted. 

Accessibility permissions & adbd 
----
Accessibility permissions can be easily abused to capture keystrokes and screenshots. There was a time when Google even considered removing them from Google Play Store.  
(https://www.xda-developers.com/google-threatening-removal-accessibility-services-play-store/)

ADB tools, like uiautomator, can capture screen taps and some keystrokes too.

Function Hooking and App Vulnerability 
----
Function hooking goes beyond keylogging, but attackers can target all the default keyboard apps on the phones.

In the same sense, the attacker can look for vulnerabilities in the all common keyboard apps and steal data directly from it. 


Side-channel Attack, attacking the Kernel and Linux Interrupt handling 
----
This was almost god-sent. I found a research paper, git and other documentation on this topic:

GIT | https://github.com/IAIK/keydrown  
PDF | https://arxiv.org/abs/1706.06381   
VIDEO | https://www.youtube.com/watch?v=limElEZNdS8  
SLIDE | https://misc0110.net/web/files/keydrown_slides.pdf  

Some points from the docs/video 
* Interrupt-timing attacks  
* Multiple Prime+Probe attack on the Kernel  
* Flush+Reload attack 


***

Software Keyloggers 
----

* Application keylogger
   * EV tool against /dev/input ( http://manpages.ubuntu.com/manpages/trusty/man1/evtest.1.html )
* Kernel keylogger
* Rootkit keylogger
* Device driver keylogger 
* Hypervisor-based keylogger 
* Form-grabbing based keylogger 

***

***
