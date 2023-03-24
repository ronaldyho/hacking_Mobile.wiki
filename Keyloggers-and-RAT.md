Networking 
----
Most keyboard applications come with autocomplete, and autocomplete (on most solutions) include sending of keystrokes over the internet. This activity can be easily logged/captured and frequently sent/received unencrypted. 


Accessibility permissions & adbd 
----
Accessibility permissions can be easily abused to capture keystrokes and screenshots. There was a time when Google even considered removing them from Google Play Store.  
(https://www.xda-developers.com/google-threatening-removal-accessibility-services-play-store/)

ADB tools, like uiautomator, can capture screen taps and some keystrokes too.

A hypothetical attack scenario can go like this:
- The malicious app can record our Apps' login password. After that it can record all the screen taps and characters typed by the end-user. 
- Then, at a time when the actual (human) user is not using the app (e.g. sleeping), it can put the device offline (airplane mode). After that, launch the App, sign in via the captured Username & Password, and performs more screen captures of all the conversations in the screens ... 

Reference: 
- Google is Threatening to Remove Apps with Accessibility Services from the Play Store, Mishaal Rahman (Nov 14, 2017), https://www.xda-developers.com/google-threatening-removal-accessibility-services-play-store/



Function Hooking and App Vulnerability 
----
Function hooking goes beyond keylogging, but attackers can target all the default keyboard apps on the phones.

In the same sense, the attacker can look for vulnerabilities in the all common keyboard apps and steal data directly from it. 

*Reference:*
- Basic Security Testing, OWASP (Oct 28, 2018), https://github.com/OWASP/owasp-mstg/blob/master/Document/0x05b-Basic-Security_Testing.md
- Encryption and VPNs alone do not protect you from Pegasus/Trident, Lookout (Sep 2, 2016), https://blog.lookout.com/pegasus-trident-encryption-vpn-protection-detection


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



Software Keyloggers 
----

* Application keylogger
   * EV tool against /dev/input ( http://manpages.ubuntu.com/manpages/trusty/man1/evtest.1.html )
* Kernel keylogger
* Rootkit keylogger
* Device driver keylogger 
* Hypervisor-based keylogger 
* Form-grabbing based keylogger 


All of the above - Remote Administration Tool (RAT)
----

An RAT makes use of a combination of exploits to control a victim's device. Some of these exploits are mentioned above. 

*Reference:*
- Gain Complete control of any Android phone with the AhMyth RAT, (Nov 15, 2017), https://null-byte.wonderhowto.com/how-to/gain-complete-control-any-android-phone-with-ahmyth-rat-0180960/ 
- Pegasus Malware (RAT), https://sea.pcmag.com/news/29458/pegasus-spyware-targets-ios-android-devices-in-the-us 

