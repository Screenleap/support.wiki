# Installation Issues

## How do I implement the check to see if the extension is installed and then redirect the user to the installation page if not installed?

Please take a look at line 50-64 of the source for https://www.screenleap.com/install-extension for an example implementation. An example integration is:  

`    addOnload(function() {`  
        `showDialog('#checkingConfigurationDialog', false);`  
        `screenleap.checkIsExtensionEnabled(function() {`  
            `closeModals(false);`  
            `showOnlyDiv('extensionAlreadyEnabled');`  
        `}, function() {`  
            `screenleap.checkIsExtensionInstalled(function() {`  
                `closeModals(false);`  
                `showOnlyDiv('extensionNotEnabled');`  
            `}, function() {`  
                `closeModals(false);`  
                `showOnlyDiv('installExtension');`  
            `});`  
        `});`  
    `});`  

# Startup Issues

# General Troubleshooting

Sometimes the browser extension can get stuck while starting up a screen share. When this happens, there are a few ways to try to fix it:  
1. Restart your browser.  
2. Restart your computer.  
3. Uninstall and reinstall the browser extension.  

