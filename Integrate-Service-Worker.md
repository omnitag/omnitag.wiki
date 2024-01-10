## Integrate Service Worker

### Download javascript Service Work file.

Please Download the `omni-service-worker.js` file by clicking on the link provided below. 

[omni-service-worker.js](https://omnitag.omniscientai.com/omni-service-worker.js).


Ensure that you do not make any modifications to the file, either in terms of content or the file name.

### Upload the file to your server

 Place the omni-service-worker.js file in the root directory of your web application. For example, if your website is hosted at `https://example.com`, the service worker file should be accessible at `https://example.com/omni-service-worker.js`. 

- Ensure that the directory of the file is publicly accessible.
- Make sure your website is served over HTTPS.
- The file must be served with a header: `content-type: application/javascript; charset=utf-8`.

###  Omnitag Intergrate
  Make sure you have already integrate with omnitag SDK as well.
  
  For more details, please See https://github.com/omnitag/omnitag/wiki

## Multi Subdomains

 If your website has subdomains, such as `shop.example.com`, `abcd.example.com`, and `www.example.com`.

For native opt-in, `omni-service-worker.js` must be accessible from each subdomain.

- `shop.example.com/omni-service-worker.js`
- `abcd.example.com/omni-service-worker.js`
- `www.example.com/omni-service-worker.js`

Also, ensure that each site has successfully integrated with the omnitag SDK.