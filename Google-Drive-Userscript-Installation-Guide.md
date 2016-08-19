This guide will walk you through installing the userscript necessary for playing media hosted by Google Drive on newer CyTube installations. If you already know what a usercript is, get it [here](https://cytu.be/js/cytube-google-drive.user.js).

# Table of Contents
  1. [Purpose](#wiki-purpose)
  2. [Chrome](#wiki-chrome)
  3. [Firefox](#wiki-firefox)
  4. [Other browsers](#wiki-other-browsers)

# Purpose
Google has changed the way their Docs/Drive service functions repeatedly in the past, which has lead to feature outages roughly twice a year on CyTube. Rather than constantly trying to hack around their changes, some of which are precisely aimed at preventing sites like CyTube using their service, we have decided to deploy a solution that lets the client retrieve the necessary metadata themselves. This can not be done from the code on the site because of a security feature of web browsers called _same-origin policy_, or more commonly known as [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS), which requires resources fetched from offsite locations come with certain authorization headers which Google does not provide. In order to bypass this restriction we need to deploy a userscript, which operates in a more privileged context than scripts running from within sites and can bypass CORS.

# Chrome
In order to run userscripts on Chrome you will need to install a userscript host browser extension called [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo). Once you've installed it opening the [userscript link](https://cytu.be/js/cytube-google-drive.user.js) should turn the tab into an installation dialogue. Here you may review the source code of the userscript. Once you are satisfied it only does what we said it does, click the install button. You may now return to CyTube and view Google Drive content without issue.

1. Open the [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) page on the Chrome web store.  
   ![Tampermonkey Extension](http://i.imgur.com/sgQfsAw.png)
2. Install it.  
   ![Confirming Tampermonkey](http://i.imgur.com/zA6zzKN.png)
3. Install the [userscript](https://cytu.be/js/cytube-google-drive.user.js).  
   ![Installing the userscript](http://i.imgur.com/fssRiFO.png)

***

# Firefox
In order to run userscripts on Firefox you will need to install a userscript host browser extension called [Greasemonkey](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/). Installing it will require a browser restart. Once you've installed it opening the [userscript link](https://cytu.be/js/cytube-google-drive.user.js) should open up an installation dialogue. You may click "Show Script Source" to review the source code of the script before installation if you wish, or just click install. You may now return to CyTube and view Google Drive content without issue.

1. Open the [Greasemonkey](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/) page on Mozilla Add-ons  
   ![Greasemonkey Extension](http://i.imgur.com/2WMFk1b.png)
2. Install it.  
   ![Confirming Greasemonkey](http://i.imgur.com/iHZ6qrK.png)
3. Restart the browser.  
   ![Restart browser prompt](http://i.imgur.com/L1YjFks.png)
4. Install the [userscript](https://cytu.be/js/cytube-google-drive.user.js).  
   ![Installing the userscript](http://i.imgur.com/X5NARBh.png)

***

# Other browsers
Other browsers should work much the same way, install a userscript host extension/plugin and then installing the userscript into it. [Tampermonkey](http://tampermonkey.net/) supports most browsers.