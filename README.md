This list can be used to block cookie banner popup at DNS level, so you don’t need Adblock software. 
The list should work with AdGuardHome, Pi-Hole, Blocky, Ferrous DNS and probably more :)

Rules for what ends on the lists:
- Only block what is necessary to stop the popup without breaking the site.
- Target subdomain like cmp. and consent., otherwise block CMP-vendors website domain eg. cookierocks.com had the script in what looked like a Wordpress upload.
- CMP vendors’ website is not the target, only the domain that is responsible for the popup.
- Some websites do cookie management via GTM (separate list)

### consent-block.txt:
List of domains hosting a JavaScript to make the popup.
### gtm-block.txt:
List of domains hosting Google Tag Manager. Sometimes used to manage the popu.
### consent+gtm-block.txt: (when I get to it)
Combination of both consent-block.txt and gtm-block.txt 

## Help 
You can help by fork + pull request with a description of what website you get the cookie banner popup.
