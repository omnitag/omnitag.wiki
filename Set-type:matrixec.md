### 加入購物車
* Name: OmniSegment - AddToCart
* Position: head
```
<!-- OmniSegment -->
<script>
window.i13n &&
  window.i13n.addToCart({
    addtocart_product_no_list: "[addtocart_product_no_list]",
    addtocart_standard_sale_price_list: "[addtocart_standard_sale_price_list]",
    addtocart_product_name: "[addtocart_product_name]",
    addtocart_product_brand_name: "[addtocart_product_brand_name]",
    addtocart_product_pic_url: "[addtocart_product_pic_url]",
    addtocart_product_url: "[addtocart_product_url]",
    addtocart_qty: "[addtocart_qty]",
  });
</script>
<!-- End OmniSegment -->
```

### 全站頁面
* Name: Omnisegment - All Site
* Position: head
```
<!-- Omnisegment -->
<script>
window.i13nUID = '[member_sn]';
window.i13nCurrency = '[website_currency_id]';
</script>
<script defer src="https://omnitag.omniscientai.com/tag.js?id=rubys"></script>
<!-- End Omnisegment -->
```

### 商品分類頁
* Name: OmniSegment - Impressions
* Position: body
```
<!-- OmniSegment -->
<script>
window.i13nData = {product_no_list: "[product_no_list]"};
</script>
<!-- End OmniSegment -->
```

### 商品明細頁
* Name: OmniSegment - Product Detail Impressions
* Position: head
```
<!-- OmniSegment -->
<script>
window.i13nData = {
page_category_id: "[page_category_id]",
page_category_name: "[page_category_name]",
product_sn: "[product_sn]",
product_no: "[product_no]",
product_price: "[product_price]",
product_name: "[product_name]",
product_brand_name: "[product_brand_name]",
product_pic_url: "[product_pic_url]",
product_url: "[product_url]",
};
</script>
<!-- End OmniSegment -->
```

### 商品館別頁
* Name: OmniSegment - Impressions
* Position: body
```
<!-- OmniSegment -->
<script>
window.i13nData = {product_no_list: "[product_no_list]"};
</script>
<!-- End OmniSegment -->
```

### 購物車結帳頁
* Name: OmniSegment - Checkout
* Position: head
```
<!-- OmniSegment -->
<script>
window.i13nData = {
    cart_product_no_list: "[cart_product_no_list]",
    cart_product_sn_list: "[cart_product_sn_list]",
    cart_product_price_list: "[cart_product_price_list]",
    cart_product_quantity_list: "[cart_product_quantity_list]",
    cart_product_no_list_a: "[cart_product_no_list_a]",
    cart_product_sn_list_a: "[cart_product_sn_list_a]",
    cart_product_price_list_a: "[cart_product_price_list_a]",
    cart_product_quantity_list_a: "[cart_product_quantity_list_a]",
    cart_price: "[cart_price]",
 };
</script>
<!-- End OmniSegment -->
```

### 訂購完成頁
* Name: OmniSegment - Purchase
* Position: head
```
<!-- OmniSegment -->
<script>
window.i13nData = {
order_no: "[order_no]",
order_price: "[order_price]",
order_product_no_list: "[order_product_no_list]",
order_standard_no_list: "[order_standard_no_list]",
order_product_sn_list: "[order_product_sn_list]",
order_product_price_list: "[order_product_price_list]",
order_product_quantity_list: "[order_product_quantity_list]",
order_product_no_list_a: "[order_product_no_list_a]",
order_standard_no_list_a: "[order_standard_no_list_a]",
order_product_sn_list_a: "[order_product_sn_list_a]",
order_product_price_list_a: "[order_product_price_list_a]",
order_product_quantity_list_a: "[order_product_quantity_list_a]",
order_product_quantity_total: "[order_product_quantity_total]"
};
</script>
<!-- End OmniSegment -->
```