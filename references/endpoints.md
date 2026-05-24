---
name: nhanh-api-v3-endpoints
description: Complete endpoint schemas for Nhanh.vn API v3.0 — all request parameters, response fields, filters, sort options, and data options for every POS and Vpage endpoint. Use this when you need the exact field name, type, or structure for a specific API call.
---

# Nhanh.vn API v3.0 — Endpoint Schemas

Full request/response schemas for all endpoints. See `SKILL.md` for quick reference and recipes. See `constants.md` for enumerated values.

**Base domains:**
- POS: `https://pos.open.nhanh.vn/v3.0/`
- Vpage: `https://vpage.open.nhanh.vn/v3.0/`

**Common headers for all requests:**
- `Authorization: {accessToken}`
- `Content-Type: application/json`

---

## Business

### Warehouse List — `POST business/depot`

Body: `{"filters": {"ids": []}}`

Response:
```
{id, code, name, mobile, location: {cityId, cityName, districtId, districtName, wardId, wardName, address}}
```

### Staff List — `POST business/user`

Filters: `ids` (array, max 100)

Response:
```
{id, username, fullName, email, mobile, roleName, depots: [{id, name}]}
```
`depots` empty = access to all warehouses.

### Department List — `POST business/department`

Filters: `name`, `code`, `status` (1=Active, 2=Inactive)

Response: `{id, parentId, code, name, status, createdAt}`

### Supplier List — `POST business/supplier`

Filters: `id` (int)

Response: `{id, name, mobile}`

### Add Supplier — `POST business/addsupplier`

| Field | Type | Required | Notes |
|---|---|---|---|
| name | string | Yes | |
| code | string | | |
| mobile | string | | |
| email | string | | |
| address | string | | |
| taxCode | string | | |
| typeId | int | | 1=Individual, 2=Business |
| personalId | string | | |
| note | string | | |
| bank | object | | {name, branch, accountNumber, accountHolder} |

Response: `{id, status}`

---

## Product

### Product List — `POST product/list`

Max 100/page. Use `updatedAtFrom`/`updatedAtTo` for incremental sync.

Filters:
| Key | Type | Notes |
|---|---|---|
| ids | array | Max 100 |
| name | string | Searches name, code, barcode |
| parentId | int | -1=standalone, -2=parent |
| categoryIds | array | Parent includes children |
| status | array | Product status values |
| price | array | {from, to} |
| brandIds | array | Parent includes children |
| imei | string | |
| updatedAtFrom | int | Timestamp |
| updatedAtTo | int | Timestamp |

Sort: `id` (desc/asc)

DataOptions: (none documented)

Response:
```
{id, parentId, code, barcode, name, otherName, status, priceVatMode, importPriceVatMode,
 categoryId, internalCategoryId,
 prices: {retail, retailVat, import, importVat, old, wholesale, avgCost},
 images: {avatar, others[]},
 warranty: {month, phone, address},
 brandId, type, shipping: {width, height, length, weight}, countryName,
 units: {name, list: [{id, name, quantity, price: {retail, import, wholesale}}]},
 combos: [{id, code, name, quantity}],
 inventory: {remain, shipping, damaged, holding, transfering, available,
             warranty: {remain, holding},
             depots: [{id, remain, shipping, damaged, holding, transfering, available, warranty: {remain, holding}}]},
 attributes: [{id, name, nameOther, value, code, codeOther}],
 updatedAt, createdAt}
```

### Add Product — `POST product/add`

Body is an **array** (max 100).

| Field | Type | Required | Notes |
|---|---|---|---|
| appProductId | string | Yes | Your system's ID |
| name | string(255) | Yes | |
| code | string | | |
| barcode | string | | |
| shippingWeight | double | | Grams |
| vat | int | | 5, 8, 10... |
| priceVatMode | int | | 1=incl VAT, 2=excl VAT |
| price | double | | Retail price |
| oldPrice | double | | |
| importPrice | double | | |
| importPriceVatMode | int | | |
| importPriceVat | double | | |
| wholesalePrice | double | | |
| status | int | | |
| categoryId | int | | |
| unit | string | | |
| description | text | | |
| content | text | | |
| externalImages | array | | URLs |
| tagIds | array | | Max 30 tags total |

Response: `[{id, appProductId, barcode}]`

### Edit Product — `POST product/edit`

Single object (NOT array). Same fields as Add plus `id` (required).

Response: `[{id, appProductId, barcode}]`

### Product Detail — `POST product/detail`

Body: `{"filters": {"id": "123"}}`

Response: Full product object including category, internalCategory, prices, vat, images, warranty, brand, type, shipping, countryName, units, combos, inventory (with depots), attributes, suppliers, videos, branchPrices, childs.

### Inventory List — `POST product/inventory`

Lighter than product/list. Supports time-based inventory change filtering.

Filters: `ids`, `name`, `depotIds`, `categoryId`, `status`, `brandIds`, `updatedAtFrom`, `updatedAtTo`

Sort: `productId` (desc/asc)

Response:
```
{productId, barcode, name,
 prices: {retail, wholesale, import, avgCost},
 inventory: {remain, shipping, damaged, holding, transfering, available,
             warranty: {remain, holding},
             depots: [{id, remain, shipping, damaged, holding, transfering, available, warranty: {remain, holding}}]}}
```

### Product Category — `POST product/category`

Filters: `ids`, `name`, `code`, `status`

Response: `{id, parentId, code, name, order, image, content, status}`

### Internal Category — `POST product/internalcategory`

Filters: `ids`, `name`, `code`

Response: `{id, parentId, name, code}`

### Brand List — `POST product/brand`

Filters: `ids`, `name`, `code`, `status`

Response: `{id, code, name, status, parentId, createdAt}`

### Unit List — `POST product/unit`

Used for multi-unit products.

### Batch List — `POST product/batch`

### Product Tags — `POST product/tags`

### Supplier Product — `POST product/supplierproduct`

### Combo Product — `POST product/combo`

### IMEI List — `POST product/imei`

### IMEI History — `POST product/imeihistory`

### Sold IMEI — `POST product/imeisold`

### Expiring Products — `POST product/expire`

### Gift Products — `POST product/gift`

### External Images — `POST product/externalimage`

---

## Order

### Order List — `POST order/list`

**31-day window limit.** Without `createdAtFrom`, defaults to most recent 31 days.

Filters:
| Key | Type | Notes |
|---|---|---|
| createdAtFrom | int | Timestamp |
| createdAtTo | int | Timestamp |
| deliveryAtFrom | int | Timestamp |
| deliveryAtTo | int | Timestamp |
| updatedAtFrom | int | Timestamp |
| updatedAtTo | int | Timestamp |
| ids | array | Order IDs |
| statuses | array | Status values |
| saleChannels | array | Channel IDs |
| depotIds | array | Warehouse IDs |
| type | int | Order type |
| handoverId | int | Handover report ID |
| carrier | object | {id, code} |
| shippingAddress | object | {id, mobile, cityId, districtId, wardId} |

DataOptions: `marketing` (1=include UTM), `comboItems` (1=include combo children)

Response:
```
info: {id, depotId, pickupDepotId, type, status, createdByName, createdById, saleName, saleId,
       packedByName, packedById, customerCareId, customerCareName, createdAt, updatedAt, confirmedAt,
       packedAt, description, privateDescription, orderIndex, reason, handoverIds, tags, trackingUrl}

channel: {appOrderId, saleChannel, trafficSource, pageId, conversationId, fbAdsId, fbPsid,
          domain, shopName, shopId,
          affiliate: {code, value, bonus, bonusRate},
          marketting: {utmSource, utmMedium, utmCampaign}}

shippingAddress: {id, code, name, mobile, email, address, birthday, cityId, districtId, wardId, location}

products[]: {id, typeId, code, name, appProductId, weight, quantity, originalQuantity, price, discount,
             avgCost, vat, description, imeiId, imei, imeiIds, imeiCodes, priceListName,
             transactionFee, paymentStatus, partialReturnStatus, usedPoints, usedPointAmount,
             batch: {id, name, manufactureDate, expiredDate},
             unit: {id, name, quantity, originalQuantity, price},
             gifts[], combos[]}

carrier: {id, name, service: {id, name, code, type}, carrierCode, fullCarrierCode, carrierSortCode,
          packageCode, checkGoods, sendCarrierType, sendCarrierAt, deliveryAt, isPartDelivery,
          isDeclaredFee, declaredValue, declaredFee, carrierPromotionCode, weight,
          shipFee, codFee, overWeightShipFee, returnFee, customerShipFee, ecomFee, carrierPaymentStatus}

payment: {usedPoints: {points, amount}, vat: {percent, amount, taxCode, taxDate},
          discount: {percent, amount}, couponCode, debtDueDate,
          deposit: {amount, accountId, name}, transfer: {amount, accountId, name},
          credit: {amount, accountId, code, name}, codAmount, businessPayment, businessPaymentStatus}
```

### Add Order — `POST order/add`

Body keys: `info`, `channel`, `shippingAddress`, `carrier`, `products`, `payment`

**info:** {depotId, type, saleId, createdById, description, privateDescription, status, tagIds}

**channel:** {appOrderId (required), sourceName, affiliate: {code, value, bonus}, marketing: {utmCampaign, utmSource, utmMedium}}

**shippingAddress:** {name (req), mobile (req), email, address, cityId, districtId, wardId, locationVersion}

**carrier:** {id, sendCarrierType, serviceId, serviceCode, accountId, shopId, allowTest, deliveryDate, customerShipFee, isPartDelivery, isDeclaredValue, declaredValue, autoSend, extraServices}

**products[]:** {id (req), price (req), quantity (req), imeis, vat, priceVatMode, discount, description, gifts: [{id, quantity, price}]}

**payment:** {depositAmount, depositAccountId, transferAmount, transferAccountId, couponCode, usedPoints, discountAmount, discountType}

Response: `{id, trackingUrl}`

### Edit Order — `POST order/edit`

Body keys: `info`, `carrier`, `payment`

**info:** {id (req), description, privateDescription, status, tagIds}

**carrier:** {id, serviceId, sendCarrierType, serviceCode, accountId, shopId, allowTest, deliveryDate, customerShipFee, autoSend}

**payment:** {transferAmount, transferAccountId, code}

Response: `{}`

### Cancel Carrier — `POST order/cancelcarrier`

Body: `{"orderId": 14905641}`

Errors: ERR_ORDER_CARRIER_NOT_YET_SENT, ERR_ORDER_CARRIER_NO_API_CANCEL, ERR_ORDER_CARRIER_REJECT

### Order History — `POST order/history`

Filters: `orderIds` (max 100, required), `type` ("loguser"/"logcarrier"), `createdAtFrom`, `createdAtTo`, `steps` (array)

Response: `{logId, orderId, step, status: {old, new}, createdAt, createdById, createdBy}`

### Order Tags — `POST order/tags`

### Add Complain — `POST order/addcomplain`

### Order Source — `POST order/source`

---

## Shipping

### Location List — `POST shipping/location`

Filters: `locationVersion` (v1/v2, required), `type` (CITY/DISTRICT/WARD, required), `parentId`

Response: `{id, name, otherName}`

### Shipping Fee — `POST shipping/fee`

Filters:
| Key | Type | Required | Notes |
|---|---|---|---|
| type | int | Yes | 1=Nhanh, 2=shop's own |
| depotId | int | | |
| shippingWeight | int | Yes | Grams |
| price | int | | Total product price |
| totalCod | int | | COD amount |
| carrier | object | | {id, service, ids[], isDeclaredValue, declaredValue, promotionCode, extraServices} |
| shippingFrom | object | Yes | {cityId, districtId, wardId, address, locationVersion} |
| shippingTo | object | Yes | Same as shippingFrom |

Response:
```
{logo, carrier: {id, accountId, accountName, shopId},
 service: {id, name, code, description},
 shipFee, codFee, declaredFee, customerShipFee}
```

### Carrier List — `GET shipping/carrier`

Response: `{id, name, logo, status, shortName, services: [{id, name, description}]}`

---

## Customer

### Customer List — `POST customer/list`

Filters: `ids` (max 100), `mobile`, `lastBoughtDateFrom/To` (yyyy-mm-dd), `updatedAtFrom/To` (timestamp), `type` (1=Retail, 2=Wholesale, 3=Agent)

Response:
```
{id, type, name, mobile, code, gender, address, email, birthday, points, saleName, startedDate,
 taxCode, totalAmount, updatedAt,
 locations: {cityId, districtId, wardId}, location: {cityId, wardId},
 business: {name, address}, level: {id, name}, group: {id, name}}
```

### Add Customer — `POST customer/add`

Body is an **array** (max 100).

| Field | Type | Required |
|---|---|---|
| name | string | Yes |
| mobile | string | Yes |
| type | int | 1=Retail (default), 2=Wholesale |
| address | string | |
| gender | int | 1=Male, 2=Female |
| birthday | date | Y-m-d |
| locations | array | [{cityId, districtId, wardId}] |
| email | string | |
| pid | string | Citizen ID |
| groupId | int | |
| tagIds | array | |
| points | int | |
| taxCode | string | |
| businessName | string | |
| businessAddress | string | |
| description | string | |
| facebookLink | string | |
| fromCustomer | string | Referrer phone |
| saleName | string | Employee username |

Response: `[{id, mobile}]`

### Customer Tags — `POST customer/tags`

---

## Bill

### Bill List — `POST bill/list`

**31-day window limit.**

Filters: `ids` (max 100), `type` (1=Import, 2=Export), `modes` (array), `depotIds`, `orderIds` (max 100), `customerId`, `customerMobile`, `fromDate`, `toDate`

DataOptions: `giftProducts` (1=include), `tags` (1=include)

Response:
```
{id, orderId, requirementBillId, inventoryCheckId, warrantyBillId, depotId, date, type, mode, description,
 related: {type, parentId, billId, businessId, depotId, requirementBillId, userId, userName},
 customer: {id, name, mobile, address},
 created: {id, name, createdAt},
 sale: {id, name, saleBonus},
 technicalStaff: {id, name},
 supplier: {id, name},
 products[]: {imexId, id, code, barcode, name, imeiId, imei, quantity, price, discount, extendedWarrantyAmount, vat: {percent, amount}, amount, giftProducts},
 payment: {amount, customerAmount, discount, points, usedPoints: {points, amount},
           transfer: {accountId, name, amount}, cash: {accountId, name, amount},
           installment: {accountId, name, amount}, credit: {accountId, name, code, amount},
           coupon: {code, value, amount}, returnFee, returnAmount},
 customerSource: {id, name},
 tags}
```

### Retail Bill List — `POST bill/retail`

### Add Retail Bill — `POST bill/addretail`

Max 100 products. Per-product discounts only. No order-level discounts. No coupon codes for product discounts. No gift products (use price=0).

Body:
| Field | Type | Required |
|---|---|---|
| depotId | int | Yes |
| customer | object | {id, name, mobile, email, address, cityLocationId, districtLocationId, wardLocationId, facebookLink, birthday, gender, groupId, businessName, businessAddress, taxCode, description, tagIds} |
| products | array | [{id (req), quantity (req), priceVatMode, price, discount: {type, value}, vat, imeis, unitId, batchId, extendedWarrantyId, extendedWarrantyMonths, extendedWarrantyMoney, description}] |
| saleId | int | |
| technicalStaffId | int | |
| description | string | |
| tagIds | array | |
| payment | object | {usedPoints, customerAmount, cash: {accountId, value}, transfer: {accountId, value}, credit: {accountId, value, code}, installment: {id, value, code}, debtDueDate} |
| invoice | object | {createDraft: 1} or {publish: 1} |

Response: `{id, totalAmount}`

E-invoice errors: ERR_INVOICE_NO_SETTING, ERR_INVOICE_PRODUCT_NO_DECLARED_VAT, ERR_INVOICE_PRODUCT_NO_MATCH, ERR_INVOICE_BLOCK_TAG, ERR_INVOICE_BLOCK_PRODUCT

### Draft Bill List — `POST bill/draftlist`

### Draft Bill Products — `POST bill/draftproducts`

### Import/Export Summary — `POST bill/imexs`

---

## Inventory

### Supplier Import — `POST inventory/importsupplier`

| Field | Type | Required |
|---|---|---|
| depotId | int | Yes |
| supplierId | int | Yes |
| products | array | [{id, quantity, price, discount, vat, imeis, unitId, batchId, weight, expiredDate, priorWarningDays, description}] |
| description | string | |
| tagIds | array | |
| payment | object | {manualDiscountType, manualDiscount, cash: {accountId, value}, transfer: {accountId, value}} |
| debtDueDate | string | Y-m-d |
| updateImportPrice | int | 1=yes |

Response: `{id, totalAmount}`

### Supplier Export — `POST inventory/exportsupplier`

### Other Import — `POST inventory/importother`

Same as Supplier Import but with optional `customer` object instead of `supplierId`.

### Other Export — `POST inventory/exportother`

### Inventory Archive — `POST inventory/archive`

---

## Accounting

### Transaction List — `POST accounting/transaction`

Max 100/page.

Filters: `id`, `fromDate`, `toDate` (yyyy-mm-dd), `typeDate` (1=transaction date, 2=creation date), `type`, `mode`, `filterMode` (1=auto, 2=non-auto), `contactType` (1=Customer, 2=Supplier, 3=Installment, 4=Employee, 20=Other, 21=E-commerce)

Response:
```
{id, date, type, mode, amount, itemType, itemId, documentCode, description,
 items: [{amount, itemType, itemId, description, credit: {id, name, code}, debit: {id, name, code}}],
 depot: {id, name}, contact: {id, name, code}, created: {id, name, createdAt}}
```

### Customer Debts — `POST accounting/debts`

Filters: `id`, `fromDate`, `toDate`, `code`, `name`, `address`, `mobile`, `itemSubType` (1=Retail, 2=Wholesale, 3=Agent), `debtType` (1=Receivable, 2=Payable, 3=Both), `lastRemain` (JSON: {from, to})

Response: `{id, code, name, mobile, address, firstDebit, firstCredit, debit, credit, receive, pay, debtLimit}`

### Accounting Account List — `POST accounting/account`

Filters: `id`, `types`, `status`

Response: `{id, parentId, type, code, name, status, label, level, depotId, createdById, createdAt}`

---

## Promotion

### Coupon Batch List — `POST promotion/batch`

Filters: `id`, `couponCode`, `productId`, `depotId`, `name`

Response:
```
{id, name, description, startDate, endDate, status, numberOfCodes, codeLength, prefix, suffix,
 valueType, value, valueMax, fromValue, toValue, notApplyWithDiscountPromotion, isCategoryApplyOnce,
 createdBy: {id, name}, totalUsedTime, totalAssign}
```

### Add Coupon Batch — `POST promotion/batchadd`

### Increase Coupon Codes — `POST promotion/batchincreasecode`

### Coupon Code List — `POST promotion/couponcode`

Filters: `batchId` (required), `code`

Response: `{depotId, code, value, valueMax, valueType, status, usedAt, totalCanUsed, totalAssigned, totalUsed, createdAt}`

### Coupon Product List — `POST promotion/couponproduct`

### Update Coupon — `POST promotion/couponupdate`

---

## E-Commerce

### Shop List — `POST ecom/shop`

Filters: `appIds` (array, empty=all)

Response: `{appId, shop: {id, name}, expriredAt, createdAt}`

Note: `expriredAt` is a typo in the API.

### Return/Refund List — `POST ecom/return`

Filters: `appId` (required: 8195/8855/8142), `shopIds`, `returnIdOrReturnTrackingNumber`, `originalEcomOrderId`, `createdFromAt`, `createdToAt`, `updatedFromAt`, `updatedToAt`, `nhanhStatuses`

Response:
```
{shopId, returnId, businessId, returnType, originalEcomOrderId,
 reasonInfor: {reasonId, reasonName},
 productsInfor: [{image, name, quantity, price, sku}],
 amount, ecomStatus: {id, name}, nhanhStatus: {id, name}, createdAt, updateAt}
```

---

## Zalo

### Send ZNS — `POST zalo/sendzns` (Deprecated)

### Send ZBS — `POST zalo/sendzbs`

| Field | Type | Required |
|---|---|---|
| zbsTemplateId | int | Yes |
| mobile | string | Yes |
| zaloOaId | int | Yes |
| keywords | string | JSON: {"KEY": "VALUE"} |

Response: `{oaBalance, quota: {remainingQuota, dailyQuota}}`

Errors: ERR_ZBS_OA_404, ERR_ZBS_INVALID_OA, ERR_ZBS_EXCEEDED_LIMIT_IN_DAY, ERR_ZBS_OA_NOT_ENOUGH_BALANCE, ERR_ZBS_INVALID_PHONE_NUMBER, ERR_ZBS_ZALO_ACCOUNT_NOT_EXISTED, ERR_ZBS_INVALID_TEMPLATE, ERR_ZBS_PROHIBITED_TIMEFRAME, ERR_ZBS_REQUIRED_KEYWORDS, ERR_ZBS_KEYWORDS_NOT_MATCH, ERR_ZBS_INVALID_KEYWORD_VALUES, ERR_ZBS_CODE_1121, ERR_ZBS_CODE_1123, ERR_ZBS_CODE_1124

---

## Vpage

### Page List — `POST page/list` (Vpage domain)

### User List — `POST user/list` (Vpage domain)

### Conversation List — `POST conversation/list` (Vpage domain)

Max 50/page.

Filters: `pageIds`, `type` (1=comments, 2=messages), `hasPhone`, `hasReply`, `status` (1=unread, 2=read), `tagIds`, `postIds`

Sort: `updatedTime` (ASC/DESC)

Response: `{id, channel, type, customerAvatar, pageId, pageUserId, pageUserName, hasReply, assignedGroupId, hasPhone, createdAt, updatedAt, lastSeenMessageAt, lastMessage, status, isFromLive, pagePostId}`

### Conversation Message List — `POST conversation/message/list` (Vpage domain)

### Conversation Reply — `POST conversation/reply` (Vpage domain)

### Conversation Tags — `POST conversation/tags` (Vpage domain)

### Update Conversation Tags — `POST conversation/tag/update` (Vpage domain)

### Order Iframe — `POST conversation/order_iframe` (Vpage domain)

### Customer List — `POST customer/list` (Vpage domain)

### Meta CAPI Send — `POST marketing/metasendcapi` (Vpage domain)

Events: Purchase, LeadSubmitted, OrderCanceled, OrderReturned

Body:
```
{eventName, conversationId,
 orderInfo: [{orderId, eventId, currency, orderValue, shippingFee, customerPhone,
              products: [{id, quantity, price, itemGroupId, title, description, additionalImageLink: {images: []}}]}]}
```

Response: `{logId, events_received, messages, fbtrace_id}`

Errors: ERR_CAPI_DISABLED, ERR_MISSING_DATASET

### Ad Account List — `POST marketing/adaccountlist` (Vpage domain)

### FMM Campaign List — `POST marketing/fmmcampaignlist` (Vpage domain)

### Topic List — `POST marketing/topiclist` (Vpage domain)

### Custom Audience List — `POST marketing/customaudiencelist` (Vpage domain)

### Create Custom Audience — `POST marketing/customaudiencecreate` (Vpage domain)

### Add Subscriber — `POST marketing/customaudienceaddsubscriber` (Vpage domain)

### Upload FB Image — `POST marketing/fbuploadimage` (Vpage domain)

### Create FMM Campaign — `POST marketing/fmmcampaigncreate` (Vpage domain)

### Resend FMM Campaign — `POST marketing/fmmcampaignresend` (Vpage domain)

### Reports — `POST bao-cao` (Vpage domain)

### Meta CAPI Report — `POST bao-cao/meticapireport` (Vpage domain)
