# Welcome to the **Namaste Frontend System Design** wiki!

How web works - 
IPS(internet provider service)- Tower- DNS(domain name system)- & Server-database -ISP-Router- wireless/ optical fiber- Laptop
How ISP architecture works 
Global ISP -Regional ISP -Local ISP
when you are running something on browser-->
Caching check done at 
* Browser(cache,service worker)
* Operating
* Router
* ISP
Example -https://glitch.com/~service-worker-stale-while-revalidate Go to network tab and check there are some of the cached data from service worker.

1.Peering which google uses skips the part of going through different stages. In this from google data sent directly to the user. 
2.Netfllix rents space from ISP keep its data there to communicate directly to the user instead of going through multiple routes in order to stream the data.

DNS-->
https://shop.whois.com/domain-registration/index.php

Server->
TCP -checks if the server is available
server sends back syn+acknowledgement

How websites works-->
1. Initially a DNS request is made where we get to know the IP address.
2. We do TCP handshake to check if server is available.
3. SSL handshake. urls with https:// do extra handshake known as SSL handshake for security purposes to encrypt data we are exchanging..
4. HTTP GET Requests are done.
Try to reduce the first minimum data to 14kb to perceive fast rendering to user.

The exchange of certificate happens at SSL and ClientKey is used for encryption of data.

How your web page renders? How is the HTML, CSS, JS rendered when received from server.
* Parse HTML to construct the DOM(1. [parsing](https://medium.com/get-started/topics?redirectTo=https%3A%2F%2Fmedium.com%2Fa-layman%2Fhow-browser-works-when-rendering-a-web-page-f49c09bec475%3Fsource%3D--------------------------------------------%26skipOnboarding%3D1#3074))
* Fetch CSS and JS resources (The rendering will be blocked until the JS downloading is completed)
* Parse CSS and build the CSSOM tree (2. [style calculation](https://medium.com/get-started/topics?redirectTo=https%3A%2F%2Fmedium.com%2Fa-layman%2Fhow-browser-works-when-rendering-a-web-page-f49c09bec475%3Fsource%3D--------------------------------------------%26skipOnboarding%3D1#95eb))
* Execute JS
* Merge DOM and CSSOM into the Render tree
* Build the layout tree (3. [layout](https://medium.com/get-started/topics?redirectTo=https%3A%2F%2Fmedium.com%2Fa-layman%2Fhow-browser-works-when-rendering-a-web-page-f49c09bec475%3Fsource%3D--------------------------------------------%26skipOnboarding%3D1#f51d))
* Build the paint tree (4. [paint](https://medium.com/get-started/topics?redirectTo=https%3A%2F%2Fmedium.com%2Fa-layman%2Fhow-browser-works-when-rendering-a-web-page-f49c09bec475%3Fsource%3D--------------------------------------------%26skipOnboarding%3D1#fc2e))
* Turn layers information into pixels on the screen (5. c[ompositing](https://medium.com/get-started/topics?redirectTo=https%3A%2F%2Fmedium.com%2Fa-layman%2Fhow-browser-works-when-rendering-a-web-page-f49c09bec475%3Fsource%3D--------------------------------------------%26skipOnboarding%3D1#84f9))
https://medium.com/a-layman/how-browser-works-when-rendering-a-web-page-f49c09bec475
![](https://miro.medium.com/v2/resize:fit:4800/format:webp/1*M2PbmrQLfnY39hYpp_0z2w.png)Communication Protocols
Rest APIs
Overview 
HTTP Req/Res with Headers
HTTP Methods
HTTP Status Codes
Best Practices + Examples