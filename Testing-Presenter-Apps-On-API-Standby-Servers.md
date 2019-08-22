## Mac App

1. Download and install the Mac installer app from https://api-standby.screenleap.com/share/mac?browser=true&api=true.
1. Start a screen share.

### Windows App

1. Do not delete the previous ScreenShare installation.
1. Stop the ScreenShare app (right click in tray and 'exit').
1. Download the Windows presenter app from https://api-standby.screenleap.com/share/win/exe?api=true . Save and overwrite it to C:/Users/[username]/AppData/Local/ScreenShare. 
1. Download the starter app from https://api-standby.screenleap.com/share/win/start-exe?api=true . Save and overwrite it to C:/Users/[username]/AppData/Local/ScreenShare. 
1. Double-click the ScreenShare.exe app to start it. Confirm that the newer version is now running from the screenshare.log logs.
1. Start a screen share.

Demo site instructions: Go to https://www.screenleap.com/api/demo and start a screen share with "useStandbyApiServers=true".
Integration instructions: Use api-standby.screenleap.com as the hostname for all your API requests. Add "useStandbyApiServers=true" to your request to create the screen share, and link to https://api-standby.screenleap.com/js/screenleap.min.js 