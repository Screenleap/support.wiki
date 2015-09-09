## General

### What ports do I need to allow in my firewall to allow for viewing a screen share?

You need to allow outbound HTTP (port 80) and HTTPS (port 443) traffic.

### What domains do I need to whitelist in my firewall to allow for viewing a screen share?

You need to allow the screenleap.com domain and all of its subdomains:  

http://*.screenleap.com/*  
https://*.screenleap.com/* 

### When I click on a link to an old viewer URL, I am told that the screen share could not be found. Shouldn't it report that the screen share has already ended?

Unfortunately, because we re-use screen share codes after a period of time, it is not possible for us to determine if an old viewer URL is for a screen share that has already ended or whether it doesn't exist.

### What are the scenarios in which a viewer would be switched from using WebSockets to image src load for a viewer?

There are two scenarios in which a viewer would be switched from using WebSockets to image src load:  
* The viewer page is attempting to make an initial image WebSocket connection to the app server and isn't able to successfully do so for more than 15 seconds.
* The viewer page attempts to reconnect to the app server using a WebSocket connection and fails to get to the OPEN state after 5 attempts.
* If the viewer image WebSocket has more than one reconnect attempts without receiving a image frame.
* A screen share has multiple viewers and the app server sees that a viewer has more than 10 queued diffs.
* The app server sees that a viewer's average lag time is more than 10 seconds.
* The app server sees that a viewer's average lag time falls outside a standard deviation of the average lag time.