# Omnitag CDN

```html
<script>
  window.i13nData = {
    tagId: "[your-tid]",  // e.g. "OA-12345678"
    uid: "[your-member-sn]",  // 🔴IMPORTANT❗🔴: User ID is required if user has login

    clientId: '[your-custom-client-id]', // Optional: System generates a clientId automatically and stores it in cookies. Override only if necessary.
    aiRecommender: { // Optional
      enabled: boolean, // default false
      platformType: "shopline" | "91app" | "cyberbiz" | "custom" | undefined, // default undefined
    } // default undefined
  };
</script>
<script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
```

## What kind of beacons should I have?

There are three types of Beacon, include **Impression**, **Action**, and **Others**.

### Impression

> Once loaded into the CDN and configured accordingly, event will automatically be sent with each webpage load.


1. **Pageview**

   > Tracking User viewing pages.
   - sample code: [pageview](#pageview)
2. **Product Impressions**
   > Tracking Product list. Such as Home page, Category page or Search result page.
   - sample code: [product-impressions](#product-impressions)
   - sample site: ["Amazon Product List"](https://www.amazon.com/international-sales-offers/b/?node=15529609011)
3. **Product Detail Impressions**
   > After clicking on the product listing, a user views the product details page.
   - sample code: [product-detail-impressions](#product-detail-impressions)

### Action

1. **Product Clicks**

   > A user expresses interest in this particular product by clicking on the product listing to view more details.
   - sample code: [product-clicks](#product-clicks)

2. **Add / Remove from Cart**

   > The user intends to buy the item by adding it to a shopping cart.
   - sample code: [add-remove-from-cart](#add-remove-from-cart)

3. **Add to Wishlist**

   > The user intends to save products they’re interested in for future consideration.
   - sample code: [add-to-wishlist](#add-to-wishlist)

4. **Checkout**

   > Check user is ready to begin the checkout process.
   - sample code: [checkout](#checkout)

5. **Purchases and Refund**

   > User completes the checkout process and submits their purchase.
   - sample code: [purchases-beacon](#purchases-beacon), [refunds](#refunds)

6. **Complete Registration**

   > When user finish the registration.
   - sample code: [complete-registration](#complete-registration)

7. **Submit a search**

   > User use any web site search engine to search products.
   - sample code: [submit-a-search](#submit-a-search)

### Others

1. **Integrate with MemberSN**

   > Mapping visit user with your web site member system.
   > The memberSN could be encode or plain, but it must be persistent and unique.
   - sample code: [send-user-id](#send-user-id)

# Parameters Explain

## window.i13nData

- Syntax

  ```javascript
  window.i13nData = {
    tagId: "[your-tid]",
    uid: "[your-member-sn]",  // 🔴IMPORTANT❗🔴: User ID is required if user has login
    clientId: "[your-custom-client-id]", // Optional: System generates a clientId automatically and stores it in cookies. Override only if necessary.
    i13nPage: {},
    nextCallback: function () {},
  };
  ```

- options

  | Key Name     | type     | Description       |
  | ------------ | -------- | -------------- |
  | tagId        | text     | tracking tag id      |
  | uid          | text     | send back the user’s membersn check [send-user-id](#send-user-id)        |
  | clientId     | text     | Client ID, serving as an identifier for session tracking. This field is optional and is typically stored in cookies, allowing the system to generate and manage it automatically for each browser session. If you wish to customize or override the default clientId stored in cookies, you can specify your custom ID here. |
  | i13nPage     | array    | page view options, more detail could check following [i13nPage](#i13npage) options.       |
  | nextCallback | function | This callback function will execute after tag_app.js library is ready, so it’s possible run before page onload. Example: [send-action-event-beacon](#send-action-event-beacon)    |

## i13nPage

| Key Name      | type    | Description          |
| -------------- | ------- | ------------------- |
| currencyCode   | text    | related currency code       |
| products       | array   | related product list [products](#products)                                           |
| impressions    | array   | same with [products](#products)      |
| detailProducts | array   | same with [products](#products)     |
| promotions     | array   | web site internal promotions      |
| p              | text    | _Page name_ (or a Content Group) which you want to tracking. This will assign to products impression list automatically if products not assign list name. The value of a content group is hierarchical text delimited by '/". Example value: _news/sports_ |
| fromP          | text    | From which page, similar with p. _Use in product detail page_ [product-detail-impressions](#product-detail-impressions)       |
| stepNo         | integer | Tracking Checkout step in which step.    |
| stepOption     | text    | The step value. for example when u in payment step, you could send which payment dose use choose such cash, credit-card      |

## window.i13n.dispatch

- Syntax

  ```javascript
  window.i13n.dispatch('action', {
    wait: 0, // optional, start from 0
    lazyKey: '[your-lazy-key]', // optional
    I13N: {
      action: 'something',
      p: 'Some page which u tracking',
      label: {moreCustomData: 'any'},
      category: 'event category',
      value: 100, // could be any calculate number such as price
      products: {...},
      stepNo: 1,
      stepOption: 'cash'
    }
  });
  ```

- options

  | Key Name | type   | Description          |
  | -------- | ------ | ------------------------------ |
  | wait     | int    | This action will keep in localstorage first and You decide wait how many times. If set to 0, it will go in next page directly. check [product-clicks-with-wait](#product-clicks-with-wait)        |
  | lazyKey  | text   | lazyKey should use with "wait", If not set lazyKey, action will become multiple lazy actions, else action will keep with lazyKey. It is useful, when user will trigger same event multiple times. |
  | i13n     | object | This is for beacon options, more detail could check following [i13n](#i13n) options.      |

## i13n

| Key Name       | type           | Required | Description       |
| ---------- | -------- | --------- | ----------- |
| action         | text           |          | Event action name     |
| label          | text or object |          | Event label, Could put string or object, this field often put extra data        |
| category       | text           |          | Event category    |
| value          | number         |          | Event value which could calculable and measurable       |
| currencyCode   | text           |          | related currency code      |
| products       | array          |          | related product list [products](#products)       |
| impressions    | array          |          | This is same with [products](#products). If choose send data with event, the action value should be "ViewContent", such as [product-detail-impressions-through-event](#product-detail-impressions-through-event).                  |
| detailProducts | array          |          | This is same with [products](#products). If choose send data with event, the action value should be "ViewContent", such as [product-detail-impressions-through-event](#product-detail-impressions-through-event).                     |
| promotions     | array          |          | Web site internal promotions. If choose send data with event, the action value should be "ViewContent", such as [product-detail-impressions-through-event](#product-detail-impressions-through-event).                          |
| p              | text           |          | _Page name_ (or a Content Group) which you want to tracking. This will assign to products impression list automatically if products not assign list name. The value of a content group is hierarchical text delimited by '/". Example value: _news/sports_ |
| fromP          | text           |          | From which page, similar with p. _Use in product detail page_ [product-detail-impressions](#product-detail-impressions)       |
| stepNo         | integer        | \*Yes    | Tracking Checkout step in which step. _Use with checkout_      |
| stepOption     | text           |          | The step value. for example when u in payment step, you could send which payment dose use choose such cash, credit-card _Use with checkout_         |

### Purchases

sample: [purchases-beacon](#purchases-beacon)

| Key Name    | type   | Required | Description   |
| ----------- | ------ | -------- | --------------------------------------- |
| purchaseId  | text   | \*Yes    | The transaction ID (e.g. T1234). _Required if the action type is purchase or refund_                                                                                                                                                      |
| refundId    | text   | \*Yes    | The transaction ID (e.g. T1234). _Required if the action type is purchase or refund_             |
| products    | array  | \*Yes    | related product list [products](#products)           |
| coupon      | text   |          | Any sales information associated with the transaction.          |
| affiliation | text   |          | The store or affiliation from which this transaction occurred (e.g. Google Store).         |
| revenue     | number |          | Specifies the total revenue or grand total associated with the transaction (e.g. 11.99). This value may include shipping, tax costs, or other adjustments to total revenue that you want to include as part of your revenue calculations. |
| tax         | number |          | The total tax associated with the transaction.          |
| shipping    | number |          | The shipping cost associated with the transaction.        |

## Products

| Key Name | type    | Required | Description            |
| -------- | ------- | -------- | ----------------------------------- |
| id       | text    | \*Yes    | The product ID (e.g. P67890). _One of id or name must be set._                       |
| name     | text    | \*Yes    | The name of the product (e.g. Android T-Shirt). _One of id or name must be set._           |
| brand    | text    |          | The brand associated with the product (e.g. Google).          |
| category | text    |          | The category to which the product belongs (e.g. Apparel). Use / as a delimiter to specify up to 5-levels of hierarchy (e.g. Apparel/Men/T-Shirts). |
| list     | text    |          | The list or collection to which the product belongs (e.g. Search Results)              |
| variant  | text    |          | The variant of the product (e.g. Black).                                |
| coupon   | text    |          | Any sales information associated with a product (e.g. SUMMER*SALE13). \_Use with purchase.*                     |
| price    | number  |          | The price of a product (e.g. 29.20).             |
| quantity | integer |          | The quantity of a product (e.g. 2). _Use with purchase._              |
| position | integer |          | The product’s position in a list or collection (e.g. 2).                |
| image    | text    |          | The product’s image url. (e.g. http://test.com/prod.jpg).           |

# Beacon Examples

## Send View Beacon With Content Group xxx

- Content Group: https://developers.google.com/analytics/devguides/collection/protocol/v1/parameters#cg_
- Syntax

  ```javascript
  i13nPage: {
    p: '[your-content-group]'
  }
  ```

- Live demo (v3): https://jsfiddle.net/8yr5Lad7/

  ```html
  <script>
    window.i13nData = {
      tagId: "[your-tid]",
      i13nPage: {
        p: "home",
      },
    };
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

## Send Action (Event) Beacon

- Event tracking: https://developers.google.com/analytics/devguides/collection/protocol/v1/parameters#events
- Syntax

  ```javascript
  window.i13n.dispatch('action', {
    I13N: {
      action: '[your-action-name]',
      label: '[use-string]', //use string
      label: { // use object
        'your-key': 'user value'
      },
      category: '[your-category]',
      value: 123, // must be number (any of measurable value)
    }
  });
  ```

- Live demo (v3): https://jsfiddle.net/6ga4wz1u/

  ```html
  <script>
    window.i13nData = {
      tagId: "[your-tid]",
      nextCallback: function () {
        window.i13n.dispatch("action", {
          I13N: {
            action: "TestClickMenu",
            label: { xxx: "anything with object / string / array" },
            category: "TestCategory",
            value: 123,
          },
        });
      },
    };
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

## Pageview
After following configuration, Pageview will be sent automatically.

```html
<script>
  window.i13nData = {
    tagId: "[your-tid]",
  };
</script>
<script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
```

## Product Impressions
After following configuration in product pages, Product Impressions will be sent.

- Syntax (impressions same with [products](#products))

  ```javascript
  i13nPage: {
    p: '[your-default-category]',
    currencyCode: '[your-currency-code]',
    impressions: '[product-list]',
  };
  ```

- Live Demo (v3): https://jsfiddle.net/29nb7pst/

  ```html
  <script>
    window.i13nData = {
      tagId: "[your-tid]",
      i13nPage: {
        p: "category list",
        currencyCode: "TWD",
        impressions: [
          {
            name: "Triblend Android T-Shirt", // Name and ID both required.
            id: "12345",
            price: "15.25",
            brand: "Google",
            category: "Apparel",
            variant: "Gray",
            list: "Search Results",
            position: 1,
          },
          {
            name: "Same list T-Shirt",
            id: "123455",
            price: "15.25",
            brand: "Google",
            category: "Apparel",
            variant: "Gray",
            list: "Search Results",
            position: 2,
          },
          {
            name: "Donut Friday Scented T-Shirt",
            id: "67890",
            price: "33.75",
            brand: "Google",
            category: "Apparel",
            variant: "Black",
            position: 1,
          },
        ],
      },
    };
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

### Product Impressions (Lazy parameter with nextCallback)

- Live Demo (v3): https://jsfiddle.net/qmwrys2a/

  ```html
  <script>
    window.i13nData = {
      tagId: "[your-tid]",
      nextCallback: function () {
        var impressions = [
          {
            name: "Triblend Android T-Shirt", // Name or ID is required.
            id: "12345",
            price: "15.25",
            brand: "Google",
            category: "Apparel",
            variant: "Gray",
            list: "Search Results",
            position: 1,
          },
          {
            name: "Same list T-Shirt",
            id: "123455",
            price: "15.25",
            brand: "Google",
            category: "Apparel",
            variant: "Gray",
            list: "Search Results",
            position: 2,
          },
        ];
        window.i13n.dispatch({
          i13nPage: {
            impressions: impressions,
            p: "category list",
            currencyCode: "TWD",
          },
        });
      },
    };
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

## Product Clicks

- Syntax

  ```javascript
  window.i13n.dispatch('action', {
    I13N: {
      action: 'ClickProduct',
      p: '[your-default-category]',
      products: [{/**your product**/}]
    }
  });
  ```

- Live Demo (v3): https://jsfiddle.net/sdr5awef/

  ```html
  <button id="my-product">click product</button>
  <script>
    window.i13nData = {
      tagId: "[your-tid]",
      nextCallback: function () {
        var prod = document.getElementById("my-product");
        prod.addEventListener("click", function () {
          window.i13n.dispatch("action", {
            I13N: {
              action: "ClickProduct",
              p: "Search Results",
              products: [
                {
                  name: "Triblend Android T-Shirt", // Name or ID is required.
                  id: "12345",
                  price: "15.25",
                  brand: "Google",
                  category: "Apparel",
                  variant: "Gray",
                  position: 1,
                },
              ],
            },
          });
        });
      },
    };
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

### Product Clicks with wait.

- Live Demo (v1): https://jsfiddle.net/4kb7n6qz/
- more detail check [windowi13ndispatch](#windowi13ndispatch)

  ```html
  <button id="my-product">click product</button>
  <script>
    window.i13nData = {
      tagId: "[your-tid]",
      nextCallback: function () {
        var prod = document.getElementById("my-product");
        prod.addEventListener("click", function () {
          window.i13n.dispatch("action", {
            wait: 0,
            I13N: {
              action: "ClickProduct",
              p: "Search Results",
              products: [
                {
                  name: "Triblend Android T-Shirt", // Name or ID is required.
                  id: "12345",
                  price: "15.25",
                  brand: "Google",
                  category: "Apparel",
                  variant: "Gray",
                  position: 1,
                },
              ],
            },
          });
        });
      },
    };
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

## Product Detail Impressions
There are two ways to implement Product detail impression. One is through event action (recommended), another is through pageview. 

### Product Detail Impressions through event (recommended)

- Syntax

  ```javascript
  window.i13n.dispatch('action', {
    I13N: {
      action: 'ViewContent', // must be ViewContent
      detailProducts: "[your-product-list]", // required
      fromP: "[your-from-page]", // optional
      currencyCode: "[your-currency-code]", // optional
    }
  });
  ```

- Live demo (v2): https://jsfiddle.net/yqa9ectk/

  ```html
  <button id="btn">Send Product Detail</button>
  <script>
    window.i13nData = {
      tagId: "[your-tid]",
      nextCallback: function () {
        var dBtn = document.getElementById("btn");
        dBtn.addEventListener("click", function () {
          window.i13n.dispatch("action", {
            I13N: {
              action: "ViewContent",
              fromP: "category list",
              currencyCode: "TWD",
              detailProducts: [
                {
                  name: "Triblend Android T-Shirt", // Name or ID is required.
                  id: "12345",
                  price: "15.25",
                  brand: "Google",
                  category: "Apparel",
                  variant: "Gray",
                },
              ],
            },
          });
        });
      },
    };
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```
### Product Detail Impressions through Pageview (deprecated)

- Syntax (detailProducts same with [products](#products))

  ```javascript
  i13nPage: {
    fromP: '[from which page]',
    currencyCode: '[your-currency-code]',
    detailProducts: '[product-list]',
  };
  ```

- Live Demo (v3): https://jsfiddle.net/vjkb1u7m/

  ```html
  <script>
    window.i13nData = {
      tagId: "[your-tid]",
      i13nPage: {
        fromP: "category list",
        currencyCode: "TWD",
        detailProducts: [
          {
            name: "Triblend Android T-Shirt", // Name or ID is required.
            id: "12345",
            price: "15.25",
            brand: "Google",
            category: "Apparel",
            variant: "Gray",
          },
        ],
      },
    };
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

## Add / Remove from Cart

- Syntax
  - add to cart

    ```javascript
    window.i13n.dispatch('action', {
      I13N: {
        action: 'AddToCart',
        products: [/**your products**/]
      }
    });
    ```

  - remove from cart

    ```javascript
    window.i13n.dispatch('action', {
      I13N: {
        action: 'RemoveFromCart',
        products: [/**your products**/]
      }
    });
    ```

- Live demo (v3): https://jsfiddle.net/bw2hdr7m/

  ```html
  <button id="add">Add To Cart</button>
  <button id="remove">Remove From Cart</button>
  <script>
    window.i13nData = {
      tagId: "[your-tid]",
      nextCallback: function () {
        var oAdd = document.getElementById("add");
        var oRemove = document.getElementById("remove");
        oAdd.addEventListener("click", function () {
          window.i13n.dispatch("action", {
            I13N: {
              action: "AddToCart",
              products: [
                {
                  name: "Triblend Android T-Shirt",
                  id: "12345",
                  price: "15.25",
                  brand: "Google",
                  category: "Apparel",
                  variant: "Gray",
                  quantity: 1,
                },
              ],
            },
          });
        });
        oRemove.addEventListener("click", function () {
          window.i13n.dispatch("action", {
            I13N: {
              action: "RemoveFromCart",
              products: [
                {
                  name: "Triblend Android T-Shirt",
                  id: "12345",
                  price: "15.25",
                  brand: "Google",
                  category: "Apparel",
                  variant: "Gray",
                  quantity: 1,
                },
              ],
            },
          });
        });
      },
    };
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

## Add to Wishlist

- Syntax

  ```javascript
  window.i13n.dispatch('action', {
    I13N: {
    action: 'AddToWishlist',
    products: [/**your products**/]
    }
  });
  ```

  ```html
  <button id="add">Add To Wishlist</button>
  <script>
    window.i13nData = {
      tagId: "[your-tid]",
      nextCallback: function () {
        var oAdd = document.getElementById("add");

        oAdd.addEventListener("click", function () {
          window.i13n.dispatch("action", {
            I13N: {
              action: "AddToWishlist",
              products: [
                {
                  name: "Triblend Android T-Shirt",
                  id: "12345",
                  price: "15.25",
                  brand: "Google",
                  category: "Apparel",
                  variant: "Gray",
                  quantity: 1,
                },
              ],
            },
          });
        });
      }
    }
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

## Promotion Impressions

- Syntax

  ```javascript
  i13nPage: {
    promotions: [/**your promotions list**/]
  };
  ```

- Live demo (v2): https://jsfiddle.net/b59tx63y/

  ```html
  <script>
    window.i13nData = {
      tagId: "[your-tid]",
      i13nPage: {
        promotions: [
          {
            id: "JUNE_PROMO13", // ID or Name is required.
            name: "June Sale",
            creative: "banner1",
            position: "slot1",
          },
          {
            id: "FREE_SHIP13",
            name: "Free Shipping Promo",
            creative: "skyscraper1",
            position: "slot2",
          },
        ],
      },
    };
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

## Promotion Clicks

- Syntax

  ```javascript
  window.i13n.dispatch('action', {
    I13N: {
      action: 'ClickPromotion',
      promotions: [/**your promotions list**/]
    }
  });
  ```

- Live demo (v2): https://jsfiddle.net/pxez8nvj/

  ```html
  <button id="my-promotion">Click Promotion</button>
  <script>
    window.i13nData = {
      tagId: "[your-tid]",
      nextCallback: function () {
        var promo = document.getElementById("my-promotion");
        promo.addEventListener("click", function () {
          window.i13n.dispatch("action", {
            I13N: {
              action: "ClickPromotion",
              promotions: [
                {
                  id: "promoObj.id", // Name or ID is required.
                  name: "promoObj.name",
                  creative: "promoObj.creative",
                  position: "promoObj.pos",
                },
              ],
            },
          });
        });
      },
    };
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

## Checkout

- Syntax

  ```javascript
  window.i13n.dispatch('action', {
    I13N: {
      action: 'Checkout',
      stepNo: 1, //your step no
      stepOption: '[any-step-data]',
      products: [/**products**/],
    }
  });
  ```

- Live Demo (v2): https://jsfiddle.net/39qakds7/

  ```html
  Payment:
  <select id="pay">
    <option>Choose One</option>
    <option>ATM</option>
    <option>Credit Card</option>
  </select>

  Shipping:
  <select id="ship">
    <option>Choose One</option>
    <option>DHL</option>
    <option>FedEx</option>
    <option>UPS</option>
  </select>

  <script>
    (function () {
      var products = [
        {
          name: "Triblend Android T-Shirt",
          id: "12345",
          price: "15.25",
          brand: "Google",
          category: "Apparel",
          variant: "Gray",
          quantity: 1,
        },
      ];
      window.i13nData = {
        tagId: "[your-tid]",
        i13nPage: {
          stepNo: 1,
          products: products,
        },
        nextCallback: function () {
          var getOptionText = window.i13n.getElValue;
          var pay = document.getElementById("pay");
          pay.addEventListener("change", function () {
            var option = getOptionText(pay);
            window.i13n.dispatch("action", {
              I13N: {
                action: "SetPayment", // could use any custom event
                stepNo: 2,
                stepOption: option,
              },
            });
          });
          var ship = document.getElementById("ship");
          ship.addEventListener("change", function () {
            var option = getOptionText(ship);
            window.i13n.dispatch("action", {
              I13N: {
                action: "SetShip", // could use any custom event
                stepNo: 3,
                stepOption: option,
              },
            });
          });
        },
      };
    })();
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

### Checkout through event

  ```html
  <script>
    var myProducts = [
      {
        // List of productFieldObjects.
        name: "Triblend Android T-Shirt", // Name or ID is required.
        id: "12345",
        price: "15.25",
        brand: "Google",
        category: "Apparel",
        variant: "Gray",
        quantity: 1,
        coupon: "", // Optional fields may be omitted or set to empty string.
      },
      {
        name: "Donut Friday Scented T-Shirt",
        id: "67890",
        price: "33.75",
        brand: "Google",
        category: "Apparel",
        variant: "Black",
        quantity: 1,
      },
    ];
    window.i13nData = {
      tagId: "[your-tid]",
      nextCallback: function () {
        window.i13n.dispatch("action", {
          I13N: {
            action: "Checkout",
            stepNo: 1,
            stepOption: "cash",
            products: myProducts,
          },
        });
      },
    };
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

## Purchases Beacon

- Syntax

  ```javascript
  window.i13n.dispatch('action', {
    I13N: {
      action: "Purchase",
      purchaseId: "[your-purchaseId]",
      affiliation: "Online Store",
      revenue: "35.43", // Total transaction value (incl. tax and shipping)
      tax: "4.90",
      shipping: "5.99",
      coupon: "SUMMER_SALE",
      products: [/**your products**/]
    }
  });
  ```

- more options [purchases](#purchases)

### Purchases through Pageview

- Live demo (v2): https://jsfiddle.net/v38f6nqu/

  ```html
  <script>
    (function () {
      var products = [
        {
          // List of productFieldObjects.
          name: "Triblend Android T-Shirt", // Name or ID is required.
          id: "12345",
          price: "15.25",
          brand: "Google",
          category: "Apparel",
          variant: "Gray",
          quantity: 1,
          coupon: "", // Optional fields may be omitted or set to empty string.
        },
        {
          name: "Donut Friday Scented T-Shirt",
          id: "67890",
          price: "33.75",
          brand: "Google",
          category: "Apparel",
          variant: "Black",
          quantity: 1,
        },
      ];
      window.i13nData = {
        tagId: "[your-tid]",
        tag: {
          gtag: {
            enabled: true,
            downstreams: ["mp"],
          },
        },
        i13nPage: {
          purchaseId: "T12345",
          affiliation: "Online Store",
          revenue: "35.43", // Total transaction value (incl. tax and shipping)
          tax: "4.90",
          shipping: "5.99",
          coupon: "SUMMER_SALE",
          products: products,
        },
      };
    })();
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

### Purchase through event

- Live demo (v2): https://jsfiddle.net/xt6pLh70/

  ```html
  <button id="purchase">Do Purchase</button>

  <script>
    (function () {
      var products = [
        {
          // List of productFieldObjects.
          name: "Triblend Android T-Shirt", // Name or ID is required.
          id: "12345",
          price: "15.25",
          brand: "Google",
          category: "Apparel",
          variant: "Gray",
          quantity: 1,
          coupon: "", // Optional fields may be omitted or set to empty string.
        },
        {
          name: "Donut Friday Scented T-Shirt",
          id: "67890",
          price: "33.75",
          brand: "Google",
          category: "Apparel",
          variant: "Black",
          quantity: 1,
        },
      ];
      window.i13nData = {
        tagId: "[your-tid]",
        nextCallback: function () {
          var dPurchase = document.getElementById("purchase");
          dPurchase.addEventListener("click", function () {
            window.i13n.dispatch("action", {
              I13N: {
                action: "Purchase",
                purchaseId: "T12345",
                affiliation: "Online Store",
                revenue: "35.43", // Total transaction value (incl. tax and shipping)
                tax: "4.90",
                shipping: "5.99",
                coupon: "SUMMER_SALE",
                products: products,
              },
            });
          });
        },
      };
    })();
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

## Refunds

- Syntax

  ```javascript
  window.i13n.dispatch('action', {
    I13N: {
        action: 'Refund', // could be any action
        refundId: 'T12345',
        products: [/* optional for partial refund */],
    }
  });
  ```

- Live Demo (v2): https://jsfiddle.net/bahky4cw/

  ```html
  <button id="full">Full refund</button>
  <button id="partial">Partial refund</button>
  <script>
    (function () {
      window.i13nData = {
        tagId: "[your-tid]",
        nextCallback: function () {
          var oFull = document.getElementById("full");
          var oPartial = document.getElementById("partial");
          var dispatch = window.i13n.dispatch;

          oFull.addEventListener("click", function () {
            dispatch("action", {
              I13N: {
                action: "Refund", // could be any action
                refundId: "T12345",
              },
            });
          });

          oPartial.addEventListener("click", function () {
            dispatch("action", {
              I13N: {
                action: "Refund", // could be any action
                refundId: "T12345",
                products: [
                  { id: "P4567", quantity: 1 }, // Product ID and quantity. Required for partial refunds.
                  { id: "P8901", quantity: 2 },
                ],
              },
            });
          });
        }
      }
    })
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

## Submit a search

- Syntax

  ```javascript
  window.i13n.dispatch("action", {
    I13N: {
      action: "Search",
      label: {
        search_string: "[your-search-keyword]"
      }
    }
  });
  ```

- Live Demo (v1): https://jsfiddle.net/9b7u4q0t/

  ```html
  Search: <input name="keyword" id="keyword" />
  <button id="submit" type="button">Go</button>
  <script>
    window.i13nData = {
      tagId: "[your-tid]",
      nextCallback: function () {
        var dKeyword = document.getElementById("keyword");
        var dSubmit = document.getElementById("submit");
        dSubmit.addEventListener("click", function () {
          window.i13n.dispatch("action", {
            I13N: {
              action: "Search",
              label: {
                search_string: dKeyword.value,
              },
            },
          });
        });
      },
    };
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

## User

### Send User ID

- Live Demo (v2): https://jsfiddle.net/qa9rsg7u/

  ```html
  <script>
    (function () {
      var userid = "xxx-001";
      window.i13nData = {
        tagId: "[your-tid]",
        uid: userid, // 🔴IMPORTANT❗🔴: User ID is required if user has login

      };
    })();
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

### Collect User Data

- Syntax

  ```javascript
  window.i13n.dispatch("action", {
    I13N: {
      action: "Lead",
      label: {
        email: "[user.name@user-email-host.xxx]"
      }
    }
  });
  ```

- Live Demo: https://jsfiddle.net/k24xgvap/

  ```html
  <script>
    window.i13nData = {
      tagId: "[your-tid]",
      nextCallback: function () {
        window.i13n.dispatch("action", {
          I13N: {
            action: "Lead",
            label: {
              email: "user.name@user-email-host.xxx",
            },
          },
        });
      },
    };
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

### Complete Registration

- Syntax

  ```javascript
  window.i13n.dispatch("action", {
    I13N: {
      action: "CompleteRegistration",
    }
  });
  ```

- Live Demo: https://jsfiddle.net/zjbofdnx/

  ```html
  User Email: <input name="email" id="email" />
  <button id="reg">Do Register</button>

  <script>
    window.i13nData = {
      tagId: "[your-tid]",
      nextCallback: function () {
        var oReg = document.getElementById("reg");
        var oEmail = document.getElementById("email");
        oReg.addEventListener("click", function () {
          window.i13n.dispatch("action", {
            I13N: {
              action: "CompleteRegistration",
              label: {
                email: oEmail.value,
              },
            },
          });
        });
      },
    };
  </script>
  <script async src="https://omnitag.omniscientai.com/tag-app.js"></script>
  ```

- options

  | Key Name | type | Description    |
  | -------- | ---- | -------------- |
  | email    | text | audience email |

# FAQ

## Handle quick redirect

Sometime page will jump to next page quickly. In that case, it could use [wait](#windowi13ndispatch) parameter to handle it.

Example for how to use wait [product-clicks-with-wait](#product-clicks-with-wait)

## Confuse with action naming, where could get more explain?

- There are multiple languages explaining from [Google](https://developers.google.com/tag-manager/enhanced-ecommerce).
- [Enhance e-commerce parameters explain](https://developers.google.com/analytics/devguides/collection/analyticsjs/enhanced-ecommerce)

## Want to know what exactly data will send to server?

We implement same protocol with [Google’s Measurement Protocol](https://developers.google.com/analytics/devguides/collection/protocol/v1/parameters).
