
### App 端環境設定 (Cordova / WebView)

1. 設定 config.xml
- Purpose： 允許 WebView 正常載入 omnitag 
```xml
<!-- Required to allow iframe to load remote URLs -->
<allow-navigation href="https://analytics.omniscientai.com/*" />
<allow-navigation href="https://omnitag.omniscientai.com/*" />

<!-- Allows JS and AJAX to access other domains -->
<access origin="https://analytics.omniscientai.com" />
<access origin="https://omnitag.omniscientai.com" />
```


- iOS 設定
  - Purpose：
    - 允許 `file://` 來源的頁面跨來源存取
    - 避免 WebView 進入背景就被暫停

```xml
<platform name="ios">
  <preference name="deployment-target" value="12.0" />
  <preference name="AllowInlineMediaPlayback" value="true" />
  <preference name="allowFileAccessFromFileURLs" value="true" />
  <preference name="allowUniversalAccessFromFileURLs" value="true" />
  <preference name="WKSuspendInBackground" value="false" />
</platform>
```
- Android 設定
  - Purpose：
    - 允許 `file://` 來源的頁面跨來源存取
    - 避免 WebView 進入背景就被暫停

```xml
<platform name="android">
  <preference name="AllowInlineMediaPlayback" value="true" />
  <preference name="allowFileAccessFromFileURLs" value="true" />
  <preference name="allowUniversalAccessFromFileURLs" value="true" />
</platform>
```

2. Content-Security-Policy（CSP）設定

顯示 iframe 的 api response Header 需要根據 app 實際運作時的 `window.location.origin` 設定 EMBED_CONTENT_SECURITY_POLICY，讓 app 正確顯示 iframe

```PYTHON
# frontpage/views.py

EMBED_CONTENT_SECURITY_POLICY = "frame-ancestors file://* app://* *;"

@method_decorator(xframe_options_exempt, name="dispatch")
class EmbedPage(TemplateView):
    template_name = "embed.html"

    @method_decorator(never_cache)
    def dispatch(self, request, *args, **kwargs):  # noqa: ANN201, ANN001, ANN002, ANN003
        response = super().dispatch(request, *args, **kwargs)
        response["Content-Security-Policy"] = EMBED_CONTENT_SECURITY_POLICY
        return response

```

### SDK 初始化

```js
# app.component.ts

// init i13nData before load omnitag
provate initializeI13nData(): void {
  window.i13nData = {
    tagId: "OA-xxxxx",
  }
}



```

### 事件追蹤
目前提供的預設事件有

- PageView
- ViewContent
- ClickProduct
- AddToCart
- RemoveFromCart
- Checkout
- Purchase
- Refund
- CompleteRegistration
- Search

#### PageView
此事件收集只需要 SDK 初始化後就會自動追蹤的事件，觸發條件為 URL 變更的時候


#### ViewContent

此事件是用來追蹤瀏覽商品

```js
window.i13n.dispatch("action", {
    I13N: {
        action: "ViewContent",
        currencyCode: "JPY",
        detailProducts: [{ id: productId, name: productName }, ...],
    },
});

```
#### ClickProduct
此事件是追蹤點擊商品行為
```js
window.i13n.dispatch("action", {
    I13N: {
        action: "ClickProduct",
        products: [{ id: productId, name: productName }, ...],
    },
});

```
#### AddToCart / RemoveFromCart

此事件是用來追蹤加入/移除購物車

```js
window.i13n.dispatch("action", {
    I13N: { 
        action: "AddToCart" or "RemoveFromCart",
        products: [{ id: productId, name: productName }, ...]
    },
});
```
#### Checkout
此事件是用來追蹤進入結帳行為
```js
window.i13n.dispatch("action", {
    I13N: {
        action: "Checkout",
        products: [{id: productId, name: productName}, ...]
    },
});

```
#### Purchase
此事件是用來追蹤中結帳行為
```js
window.i13n.dispatch("action", {
    I13N: {
        action: "Purchase",
        purchaseId, // 訂單編號
        products: [{id: productId, name: productName}, ...],
        revenue: Number(revenue), // 訂單金額
    },
});
```
#### Refund
此事件是用來追蹤退款行為
```js
window.i13n.dispatch("action", {
    I13N: {
        action: "Refund",
        refundId, // 訂單編號
    },
});
```
#### CompleteRegistration
此事件是用來追蹤註冊行為

```js
window.i13n.dispatch("action", {
    I13N: {
        action: "CompleteRegistration",
    },
});
```
#### Search
此事件是用來追蹤搜尋行為
```js
window.i13n.dispatch("action", {
    I13N: {
        action: "Search",
        label: { search_string: "search string"},
    },
});
```
#### CustomEvent
這個是每個組織可以自行設定不同的自定義事件，在 OS 後台可自行設定事件以及其參數格式

不帶參數的
```js
window.i13n.dispatch("action", {
  I13N: {
    category: "Ecommerce", //目前都給 Ecommerce
    action: "自定義事件名稱"
  },
});
```

帶入單一參數
```js
window.i13n.dispatch("action", {
  I13N: {
    category: "Ecommerce",
    action: "自定義事件名稱",
    value: "數值"
  },
});

```
帶入多個參數
```js
window.i13n.dispatch("action", {
  I13N: {
    category: "Ecommerce",
    action: "自定義事件名稱",
    value: JSON.stringify({
      param1: 1,
      param2: "信義門市",
      param3: "2023-06-07T06:09:29.167342+00:00",
      param4: "2023-06-07"
    }),
  },
});
```

