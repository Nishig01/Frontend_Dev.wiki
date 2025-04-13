* Why performance?
 * >> User Experience 
*  >> Productivity
*  >> Customer Satisfaction
*  >> Revenue & Profitability
*  >> Operational Costs
*  >> Competitive Advantage
*  >> Search engine rankings are based on performance
*  >> Business Metrics
*   >>> Session time 
*   >>> Bounce Rate (people may want to use it but because of performance may bounce back)

Understanding your users
* The device they are using
* [analytics](https://developers.google.com/analytics)
* [clue worldwide analytic](https://radar.cloudflare.com)
* [Cost of JS](https://v8.dev/blog/cost-of-javascript-2019)
* Network Quality
* Performance Metric
> ![core web vitals](https://addyosmani.com/assets/images/core-web-vitals-addy.png)
![](https://www.debugbear.com/assets/images/paint-filmstrip-1d88a47ac0abe8884a2ddb1a10e9dcae.png)
[fcp lcp](https://www.debugbear.com/docs/metrics/first-contentful-paint)
![](https://web.dev/static/articles/lcp/image/largest-contentful-paint-6c5554de0eac7.png)

[CLS](https://www.positional.com/blog/cumulative-layout-shift)

![INP](https://www.debugbear.com/dimg/10b15d11f10f6002c1d9ab48cd46c64f.png)
[INP](https://web.dev/articles/inp)
* Measuring Performance
performance measuring websites
* [sentry](https://sentry.io/welcome/)
* [microsoft clarity](https://clarity.microsoft.com)

* GPU/CPU
[JS startup performance ](https://medium.com/reloading/javascript-start-up-performance-69200f43b201)

* Problem can be at
Browser  at asset level, may not be using best practices/ Network layer / Server
* Network Optimization
* Asset Optimization
* React Optimization
* Build Optimization
* Rendering Pattern
------------------------------------------------------------------------------------
## PERFORMANCE TOOLS
1. Developer Mode
1. Simulated Data
1. Real User Data

Real User Data=
* CRUX -Chrome User Experience Report
[CRUX](https://developer.chrome.com/docs/crux/dashboard)
* [PageSpeed.web.dev](https://pagespeed.web.dev)
* requestMetrics.com
* https://requestmetrics.com
* [microsoft clarity](https://clarity.microsoft.com)
* Sentry
* Google analytics
* new relic

Simulate data-
* webpagetest.org (region wise simulation)

Developer Mode-
* Lighthouse
* Network Tab
* Performance Tab
* Test in incognito mode
* pull the inspect out
* Devices -Mobile / Desktop
1. Use lighthouse
1. Use Network tab (Priority, time tab)
1. Using different thresholds in network tab
1. Check in Disable cache in Network tab
1. In Performance tab - using snapshot, memory

***

## Network Optimization
1. Critical Rendering Path
1. Minimize HTTP requests
1. Avoid Redirection
1. Resource Hinting
1. Fetch Priority
1. Early Hints
1. HTTP upgrade methods (http 1.1 vs http2 vs http3)
1. Compression: brotli/ gzip
1. HTTP caching: Cache Control
1. Caching using Service Worker

###  Critical Rendering Path


