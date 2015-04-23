## API Issues

### What ports do I need to allow in my firewall to allow for viewing a screen share?

Screenleap using the stand HTTP and HTTPS ports (80 and 443 respectively), so as long as your firewall is set up to allow for outbound HTTP requests, you should be good to go.

### What domains do I need to whitelist to allow for viewing a screen share?

You need to allow the screenleap.com domain and all of its subdomains.

### When I click on a link to an old viewer URL, I am told that the screen share could not be found. Shouldn't it report that the screen share has already ended?

Unfortunately, because we re-use screen share codes after a period of time, it is not possible for us to determine if an old viewer URL is for a screen share that has already ended or whether it doesn't exist.