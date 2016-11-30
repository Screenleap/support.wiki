# Installation Issues

## How do I implement the check to see if the extension is installed and then redirect the user to the installation page if not installed?

You can use the `screenleap.checkIsExtensionEnabled` and `screenleap.checkIsExtensionInstalled` functions in the screenleap.js file to perform the check. Please take a look at line 50-64 of the source for https://www.screenleap.com/install-extension for an example implementation. An example implementation is:  

```
addOnload(function() {  
    // TODO: show "Checking configuration" dialog
    screenleap.checkIsExtensionEnabled(function() {  
        // TODO: 1. Hide "Checking configuration" dialog
        // TODO: 2. Show UI when extension is enabled.
    }, function() {  
        screenleap.checkIsExtensionInstalled(function() {  
            // TODO: 1. Hide "Checking configuration" dialog
            // TODO: 2. Show UI for when the extension is installed but not enabled. 
        }, function() {  
            // TODO: 1. Hide "Checking configuration" dialog
            // TODO: 2. Show UI for installing browser extension
        });  
    });  
});  
```

## How do I get the browser extension installed on my presenter's computer if it's not already installed?

If you detect that your user does not have the extension installed, you can redirect the user to https://www.screenleap.com/install-extension?redirectUrl=[REDIRECT_URL], which initiate the installation of the browser extension. Replace **[REDIRECT_URL]** with the URL of the page you want the user redirected to after the extension is installed. 

# Startup Issues

# General Troubleshooting

Sometimes the browser extension can get stuck while starting up a screen share. When this happens, there are a few ways to try to fix it:  
1. Restart your browser.  
2. Restart your computer.  
3. Uninstall and reinstall the browser extension.  

