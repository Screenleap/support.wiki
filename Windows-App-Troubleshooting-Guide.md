## Installation Issues

## Startup Issues

### The Windows app is taking a long time to start.

Each time the Windows app starts up, it checks to see if there is a new version. If there is, it will update itself before starting the screen share. If you are on a congested network or have a slow Internet connection, it may take a long time for the screen share to start up. The screen share will eventually start up however if this is the issue. 

If you are an API developer and you have set a time-out on your site to show an error to your users, if your time-out is not long enough, it may get shown to your users prematurely.

### I am getting a 5-0-0 error dialog when I try to run the Windows app.

A 5-0-0 means that the Windows app was unable to connect to the Screenleap servers and download the Screenleap.exe or ScreenShare.exe so it wasn't able to start the screen share. 

This can be caused by:
* A proxy or firewall that is blocking access to our site
* A misconfigured network 
* The failure of the Windows app to detect the proxy setting

### I am unable to start a screen share and I see "FATAL Failed to create session" in the app logs

This means that you have a firewall or proxy server that is preventing the Windows app from connecting to the Screenleap servers. Please update the firewall to allow the following connections:  

*.screenleap.com  
*.joinscreen.com  

### Unsupported Configurations

Internet Explorer on a Windows computer without .NET Framework installed that is behind a proxy that is blocking localhost