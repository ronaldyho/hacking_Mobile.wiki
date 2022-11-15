From the book Hacking and Securing iOS application book

### /private/var/mobile/Library/Keyboard/dynamic-text.dat   
A binary keyboard cache containing ordered phrases of text entered by the user. This text is cached as part of the device’s autocorrect feature, and may appear from entering text within any application on the device. Recommendation: avoid writing data to this cache, turn autocorrect off in text field input to remain private, or consider writing your own keyboard class your application.

### /private/var/mobile/Library/Cookies/Cookies.binarycookies   
Contains a standard binary cookie file containing cookies saved when web pages are displayed on the device. These can be a good indication of what websites the user has been actively visiting, and whether he has account on the site.

### private/var/mobile/Library/Caches/Snapshots   
Screenshots of the most recent states of apps at the time they were suspended (typically by pressing the Home button or receiving phone call). Every time an application suspends into the background, a snapshot is taken to produce desired aesthetic effects. This allows attackers to view last thing a user was looking at, and if they can scrape deleted files off a raw disk images.


----

https://medium.com/@b0661064248/how-can-i-get-ipa-of-any-app-which-is-available-on-app-store-3a403be7b028

1. On your iOS device, download an app which’s IPA you would like to download on your macOS device
2. Install Apple Configurator (“AC”) application on your macOS device
3. Connect the AC app with your AppleID account “Account->Sign In…”
4. Connect your iOS device to the macOS device
5. Right click on a device in the AC app, and select an action “Add->Apps…”
6. Select an app to download and click a button “Add”
7. Once the app is downloaded on you macOS device you will be asked to select an action in AC app. Do nothing at this moment
8. In Finder app go to folder “~/Library/Group Containers/K36BKF7T3D.group.com.apple.configurator/Caches/Assets/TemporaryItems/MobileApps”. In one of subfolders you will find the downloaded application
