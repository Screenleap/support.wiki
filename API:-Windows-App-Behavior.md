## Update Mechanism

The presenter app is responsible for updating the starter app. It is also responsible for initiating the update of itself by calling the starter app.  

The presenter app will check for new versions of itself:  
1. One minute after it starts up if there are no active screen shares (the run state is STOPPED). We wait one minute to give the computer time to connect to the Internet.  
2. One minute after the computer wakes up if there are no active screen shares (the run state is STOPPED). We wait one minute to give the computer time to connect to the Internet.  
3. Before presenter connect if there is a major update (.1 or more change in the version number).  
4. After the screen share ends if there is a minor update in the presenter app.  

## FAQ

### What will happen if a user attempts to start a screen share while the presenter app is updating itself?  

The share will not be successful. When updating the presenter app, we will show the "Updating app..." dialog. No screen shares will be allowed to be started during the update and the presenter app will not respond to requests to start the screen share. Once the app has been updated, it will be restarted. It will then respond to new screen share requests at that point.  

### What is the expected behavior when setting the 'Open whole screen', 'Open rectangle mode', and 'rectangle position' presenter options?

1. If you check only Open Whole screen, new screen share launches in entire screen regardless of last setting used.
2. If you check only Open in Rectangle mode, new screen share launches in rectangle mode regardless of last setting used.
3. If you check both Open Whole screen and Open in Rectangle mode, you get a fully maximized green rectangle (regardless of last rectangle size/position) and rectangle mode.
4. If you check Open Whole screen mode and specify rectangle position, it will launch in entire screen mode only if this was the last setting used. If rectangle mode was the last setting used, it launches in rectangle mode with the specified coordinates. If select window mode was the last setting used, it launches in select window mode.
5. If you check both Open Whole screen mode and  Open in Rectangle mode, and specify rectangle position, it will launch in rectangle mode with the specified coordinates every time regardless of last setting used.
