This document outlines the process for implementing cross-site tracking to monitor customer traffic from external sites, such as blogs, to an e-commerce platform using OmniTag.

### Tracking User Flow from External Sites

To identify users coming from external sites without requiring them to login on those sites, the following mechanism is used:

**URL Parameter (rcid)**: A unique referral code identifier (`rcid`) is appended to URLs on external sites that link back to the e-commerce platform. This `rcid` can be generated using `window.i13nData.getClientId()`.

```javascript
const rcid = window.i13nData.getClientId()
```

**User Identification**: When a user, already logged into the e-commerce site, clicks on a link with the `rcid` parameter from an external site, their activity is linked back to their e-commerce account, enabling the tracking of their journey from the external site.

### user's browsing data

#### external sites

<img width="896" alt="截圖 2024-03-01 上午10 26 43" src="https://github.com/omnitag/omnitag/assets/32828379/117043ae-13b9-492e-8087-3b96ef08888c">




### e-commerce site

<img width="899" alt="截圖 2024-03-01 上午10 26 23" src="https://github.com/omnitag/omnitag/assets/32828379/9f8b8b22-2919-4c93-9298-f7e9a15d103d">



