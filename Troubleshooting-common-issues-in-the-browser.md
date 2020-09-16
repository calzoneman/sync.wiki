## YouTube player shows "An error occurred. Please try again later."

This error message is internal to the YouTube player and typically means one or more of YouTube's resources failed to load.  This can sometimes be caused by privacy-oriented browser extensions (ad blockers, script blockers, PrivacyBadger, etc.) which prevent YouTube's scripts from loading on CyTube.

**2020-03-27: Many users are experiencing problems with ad-blocking extensions breaking YouTube's embedded player.  Please try disabling your ad-blocking extension and/or whitelisting YouTube**

Try:

1. Disable all extensions and restart your browser.  See if YouTube videos are now working.
2. Selectively enable extensions one by one until you discover which one breaks.
3. Configure the breaking extension to allow YouTube scripts to run on CyTube.

## YouTube does not sync / does not advance to the next video

The most common reason for this is that the YouTube API is being blocked by an extension or privacy setting in your browser.  You can find a demo video player here: https://developers.google.com/youtube/youtube_player_demo

1. In the above video player, try to enter an ID (the part after the ?v= on a youtube.com link) and update the settings.  Does it load the new video?  Try clicking play/pause and updating the seek time on the controls below the video.  Does it work?  If these things don't work, that's an indication that your browser is having a problem with YouTube's API that is unrelated to CyTube specifically.
2. Try disabling all extensions and restart your browser.  If this fixes it, you can try re-enabling extensions one by one to identify the one that breaks YouTube.
3. Try checking your privacy settings to see if third-party cookies are blocked.  CyTube itself does not rely on third-party cookies, but YouTube may.
4. Try another browser.