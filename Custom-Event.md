## 需求
讓不同產業的應用場景都能完成即時事件追蹤

## 設定
系統的設定頁面中的「自定義事件」，設定所需要擴增的事件名稱、事件參數及格式

![截圖 2023-06-07 下午3 52 07](https://github.com/beBit-tech/omnitag/assets/32828379/4024c164-43c7-493b-98db-e45ea1883979)


### Module permission
CustomEvent

## 資料格式

Event Value 事件參數，支援三種資料型態

| Data Type | Example | Note |
| :---         |     :---:      |          ---: |
| string   | "yoga"     |     |
| number     | 1       |       |
| dateTime     | 2023-06-07T06:09:29.167342+00:00       |  需要時區資訊，格式務必正確   |


## 埋碼範例

課程資訊事件

```js
    dispatch("action", {
      I13N: {
        category: "Ecommerce",
        action: "CourseInfo",
        value: JSON.stringify({
          PagesOfViewed: 1,
          CourseName: "yoga",
          CourseDate: 2023-06-07T06:09:29.167342+00:00,
        }),
      },
    });
```

## dataLayer 埋碼範例

```js
dataLayer.push({ i13n: null });
dataLayer.push({
  'i13n': {
    uid: 'uid',  //  User ID is required if user has login
    category: "Ecommerce",
    action: "Reservation", // your custom event
    value: JSON.stringify({
      NumberOfReservations: 1,
      RestaurantBranch: "信義門市",
      ReservationDate: 2023-08-30T06:09:29+08:00,
    }),
  }
});
        
```


### 瀏覽紀錄
![截圖 2023-06-07 下午3 47 23](https://github.com/beBit-tech/omnitag/assets/32828379/47b09f59-30af-4054-898d-da2d0b0a59fa)

## Troubleshooting
- Q: client 端成功發送事件了，但是 OmniSegment 中會員的瀏覽紀錄中看不到事件？
  - A: 可能是發送的事件參數資料格式錯誤，可以檢查通知中心是否收到錯誤訊息。
  - ![截圖 2023-06-07 下午1 24 11](https://github.com/beBit-tech/omnitag/assets/32828379/cb40e07c-586e-439a-9fb0-ced6c6658495)




