# Installation Issues

## How do I implement the check to see if the extension is installed and then redirect the user to the installation page if not installed?

Please take a look at line 50-64 of the source for https://www.screenleap.com/install-extension for an example implementation. An example integration is:  

```
addOnload(function() {  
    // show "Checking configuration" dialog
    screenleap.checkIsExtensionEnabled(function() {  
        // 1. Hide "Checking configuration" dialog
        // 2. Show UI when extension is enabled.
    }, function() {  
        screenleap.checkIsExtensionInstalled(function() {  
            // 1. Hide "Checking configuration" dialog
            // 2. Show UI for when the extension is installed but not enabled. 
        }, function() {  
            // 1. Hide "Checking configuration" dialog
            // 2. Show UI for installing browser extension
        });  
    });  
});  
```

# Startup Issues

# General Troubleshooting

Sometimes the browser extension can get stuck while starting up a screen share. When this happens, there are a few ways to try to fix it:  
1. Restart your browser.  
2. Restart your computer.  
3. Uninstall and reinstall the browser extension.  

