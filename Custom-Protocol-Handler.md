## Process

The process for sharing your screen using the custom protocol handler is as follows:  

1. The user initiates a new screen share.  
2. A download of the native app is initiated.  
3. We wait 20 seconds after the download is initiated to give the user time to open and run the app.  
4. After 20 seconds, we attempt to start the screen share using the custom protocol handler.  
5. We wait another 12 seconds to give the user time to allow the use of the custom protocol handler and for the app to start up.  
6. If the app hasn't started in 12 seconds, we make a call to `onScreenShareStartError` to show the user the troubleshooting instructions with a link to manually retry the custom protocol handler.  

