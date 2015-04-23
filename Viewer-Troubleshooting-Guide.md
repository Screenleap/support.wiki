## General

### What ports do I need to allow in my firewall to allow for viewing a screen share?

You need to allow outbound HTTP (port 80) and HTTPS (port 443) traffic.

### What domains do I need to whitelist in my firewall to allow for viewing a screen share?

You need to allow the screenleap.com domain and all of its subdomains:  

http://*.screenleap.com/*  
https://*.screenleap.com/*  

## API Issues

### When I click on a link to an old viewer URL, I am told that the screen share could not be found. Shouldn't it report that the screen share has already ended?

Unfortunately, because we re-use screen share codes after a period of time, it is not possible for us to determine if an old viewer URL is for a screen share that has already ended or whether it doesn't exist.