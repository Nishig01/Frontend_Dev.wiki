# Communication
## Overview
Communication Techniques
1. Short Polling - where you are continuously asking server if its ready
2. Long Polling - data once fully prepared you will get data
3. Web Sockets - you want to request in between you can give it, and whatever is ready from server is given to you
4. Server side events - you didn't wanted something still you will get the extra data.
5. Web hooks - after client is done it asks server to send data.
Reference:https://medium.com/must-know-computer-science/system-design-client-server-communication-674818ca448d
### **Short Polling **
Key attributes: 
- Short Live Connection
- No Persistent connection
- Less resource utility
- Problem with scale
Examples: Real time system, Notification, Analysis
https://medium.com/@anoopnayak1/exploring-real-time-communication-in-web-development-short-polling-vs-long-polling-ec571f5e8af8
https://medium.com/@primedruk312/short-polling-vs-long-polling-1bfae9165cec
![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*b3T7Z5GonDo__72j2OUDmQ.png)![](https://miro.medium.com/v2/resize:fit:1400/0*8QDywno3s1x67L2Q.png)
![](https://dz2cdn1.dzone.com/storage/temp/15389446-1637610523913.png)