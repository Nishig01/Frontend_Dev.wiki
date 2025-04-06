# Welcome to the **Frontend System Design** wiki!

# How web works - 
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

##How websites works-->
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
![](https://miro.medium.com/v2/resize:fit:4800/format:webp/1*M2PbmrQLfnY39hYpp_0z2w.png)

# Communication Protocols
HTTP - (Web browsing)
TCP Connection -the initial communication (are you available)
HTTP REQ
HTTP RES

HTTP/3 - (Header Compression, Faster, Improved Performance, Better network Congestion) (IOT)
(QUIC)
UDP connection is established

HTTPS - (Web browsing)
TCP Connection
public key
session key
encrypted data

WebSocket - once http connection is done it upgrades to web socket (for live chat)
HTTP Upgrade
Full Duplex

TCP - ensures no packet is dropped while communication. we can consider this as path
This happens in 3 stages
SYN - are you available
SYN+ACK
ACK

UDP - doesn't guarantee package transfer (it may get drop). Its fast.
Req
Res

SMTP - (email)
sender ->SMTP Server -> receiver

FTP - (uploading docs)
Control Channel
Data Channel

![](https://i.ytimg.com/vi/P6SZLcGE4us/hqdefault.jpg)

![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6f9e43fa-84d5-4875-817c-c2e1af75d16e_1280x1664.gif)
1. HTTP (HyperText Transfer Protocol)
HTTP is a protocol for fetching resources such as HTML documents. It is the foundation of any data exchange on the Web and it is a client-server protocol.
2. HTTP/3
HTTP/3 is the next major revision of the HTTP. It runs on QUIC, a new transport protocol designed for mobile-heavy internet usage. It relies on UDP instead of TCP, which enables faster web page responsiveness. VR applications demand more bandwidth to render intricate details of a virtual scene and will likely benefit from migrating to HTTP/3 powered by QUIC.
3.HTTPS (HyperText Transfer Protocol Secure)
HTTPS extends HTTP and uses encryption for secure communications.
4. WebSocket
 WebSocket is a protocol that provides full-duplex communications over TCP. Clients establish WebSockets to receive real-time updates from the back-end services. Unlike REST, which always “pulls” data, WebSocket enables data to be “pushed”. Applications, like online gaming, stock trading, and messaging apps leverage WebSocket for real-time communication.
5. TCP (Transmission Control Protocol)
 TCP is is designed to send packets across the internet and ensure the successful delivery of data and messages over networks. Many application-layer protocols build on top of TCP.
6. UDP (User Datagram Protocol)
 UDP sends packets directly to a target computer, without establishing a connection first. UDP is commonly used in time-sensitive communications where occasionally dropping packets is better than waiting. Voice and video traffic are often sent using this protocol.
7.SMTP (Simple Mail Transfer Protocol)
SMTP is a standard protocol to transfer electronic mail from one user to another.
8.FTP (File Transfer Protocol)
FTP is used to transfer computer files between client and server. It has separate connections for the control channel and data channel. Reference:https://medium.com/must-know-computer-science/system-design-client-server-communication-674818ca448d

Rest APIs
Overview 
HTTP Req/Res with Headers
HTTP Methods
HTTP Status Codes
Best Practices + Examples