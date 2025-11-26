
### App 端環境設定 (Cordova / WebView)

1. 設定 config.xml
- Purpose： 允許 WebView / iframe 正常載入 OmniSegment Tracking 頁面與 Tag
```xml
<!-- Required to allow iframe to load remote URLs -->
<allow-navigation href="https://analytics.omniscientai.com/*" />
<allow-navigation href="https://omnitag.omniscientai.com/*" />

<!-- Allows JS and AJAX to access other domains -->
<access origin="https://analytics.omniscientai.com" />
<access origin="https://omnitag.omniscientai.com" />
```

- When： 需要在 App 開啟內部或是外部的頁面
- Purpose： 使用 cordova-plugin-inappbrowser 讓按鈕點擊能正常開啟外部網址
```xml
<!-- Make sure the InAppBrowser plugin is available -->
<plugin name="cordova-plugin-inappbrowser" spec="~5.0.0" />
```

- iOS 設定
  - Purpose：
    - 允許 file:// 來源的頁面跨來源存取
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
    - 允許 file:// 來源的頁面跨來源存取
    - 避免 WebView 進入背景就被暫停

```xml
<platform name="android">
  <preference name="AllowInlineMediaPlayback" value="true" />
  <preference name="allowFileAccessFromFileURLs" value="true" />
  <preference name="allowUniversalAccessFromFileURLs" value="true" />
  <preference name="WebViewDebuggingEnabled" value="true" />
</platform>
```

2. Content-Security-Policy（CSP）設定

顯示 iframe 的 api response Header 需要根據 app 的 url protocol 設定 EMBED_CONTENT_SECURITY_POLICY，讓 app 正確顯示 iframe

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

