From the book Hacking and Securing iOS application book

### /private/var/mobile/Library/Keyboard/dynamic-text.dat   
A binary keyboard cache containing ordered phrases of text entered by the user. This text is cached as part of the device’s autocorrect feature, and may appear from entering text within any application on the device. Recommendation: avoid writing data to this cache, turn autocorrect off in text field input to remain private, or consider writing your own keyboard class your application.

### /private/var/mobile/Library/Cookies/Cookies.binarycookies   
Contains a standard binary cookie file containing cookies saved when web pages are displayed on the device. These can be a good indication of what websites the user has been actively visiting, and whether he has account on the site.

### private/var/mobile/Library/Caches/Snapshots   
Screenshots of the most recent states of apps at the time they were suspended (typically by pressing the Home button or receiving phone call). Every time an application suspends into the background, a snapshot is taken to produce desired aesthetic effects. This allows attackers to view last thing a user was looking at, and if they can scrape deleted files off a raw disk images.