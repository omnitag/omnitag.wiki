To track the flow of customers from external websites (like blogs) to your e-commerce site without requiring users to log in on those external sites, you'll need to append a unique referral code identifier (rcid) to the URLs linking back to your e-commerce platform. 


### Appending the rcid to URLs

By appending the rcid to the URLs, the e-commerce platform can track the user's journey from the external site to the platform, linking their browsing activity to their e-commerce account.

```javascript
const rcid = window.i13nData.getClientId()
```

The process involves modifying the URLs to include the rcid as a query parameter, like so:

```ruby
https://www.yourecommercesite.com/?rcid=rcid

```

### Tracking User Flow from External Sites

**User Identification**: When a user, already logged into the e-commerce site, clicks on a link with the `rcid` parameter from an external site, their activity is linked back to their e-commerce account, enabling the tracking of their journey from the external site.

### Browsing history

You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

#### external sites

<img width="896" alt="截圖 2024-03-01 上午10 26 43" src="https://github.com/omnitag/omnitag/assets/32828379/117043ae-13b9-492e-8087-3b96ef08888c">




### e-commerce site

<img width="899" alt="截圖 2024-03-01 上午10 26 23" src="https://github.com/omnitag/omnitag/assets/32828379/9f8b8b22-2919-4c93-9298-f7e9a15d103d">



