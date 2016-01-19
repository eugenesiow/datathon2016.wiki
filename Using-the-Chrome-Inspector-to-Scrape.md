This tutorial shows how Chrome's Developer Tools/Inspector can be used to scrape a page. We will try scraping a list of thing names and their keys/ids from data.sparkfun.com.

##Locating our element

We want to locate the element that contains the thing name and their keys/ids. Right click on the link to the first thing that you see in the list and select 'Inspect element', you should see something like this:
[[https://cloud.githubusercontent.com/assets/9078335/12423346/ead27546-bec2-11e5-82ed-a5af3590c5a1.png]]

However we want to scrape all of the links so we scroll up and select the parents, grandparents and so forth till we come to an element that includes the whole list of elements.
[[https://cloud.githubusercontent.com/assets/9078335/12423347/eaefb444-bec2-11e5-92c7-a2e19ce84b01.png]]

We select the main class which includes the list of elements.

##Using the console

1. Now switch to the console in the Inspector. Chrome places the element you inspected most recently in the $0 variable, the next most recent on $1 and so on.
2. We can now use `$$(cssSelector [,startNode])` to select a `NodeList` of `<a>` tags that we want from the `<main>` node that we have selected.
3. ``$$("span.stream-title a",$0)
Lets you select 
4. Setup your DDNS on your Pi according to this [tutorial](https://github.com/eugenesiow/noipy/wiki/Setting-up-DDNS-for-webobservatory.me)

[webobservatory.me]:http://webobservatory.me/
[No-IP]:http://www.noip.com/free
[Duck DNS]:http://www.duckdns.org/
[yDNS]:https://ydns.eu/
[Free DNS]:https://freedns.afraid.org/
[DtDNS]:https://www.dtdns.com/
[No-IP client]:https://www.noip.com/download?page=linux
[NAT]:https://en.wikipedia.org/wiki/Network_address_translation
[DHCP]:https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol
[Southampton Web Observatory]:https://webobservatory.soton.ac.uk/