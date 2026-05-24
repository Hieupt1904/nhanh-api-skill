---
name: nhanh-api-v3
description: Use when building integrations, automating workflows, or debugging API calls against Nhanh.vn's POS or Vpage platforms. Covers authentication, all v3.0 endpoints, model constants, webhooks, error codes, and rate limits. Documentation includes Vietnamese descriptions and instructions.
---

# nhanh-api-v3 Web Skill

## References

Load these files when you need deeper detail:

- [REFERENCE.md](references/REFERENCE.md) — Mental model, critical rules, decision tree, recipes, pitfalls, anti-patterns
- [endpoints.md](references/endpoints.md) — Full endpoint schemas with all request/response fields
- [constants.md](references/constants.md) — Complete model constants (product type, order status, accounting mode, etc.)
- [webhooks.md](references/webhooks.md) — Webhook event payloads and setup details

Treat `REFERENCE.md` as the source of truth for conceptual guidance. Treat the other reference files as detailed schema lookups.

## Instructions

1. **Before calling any API**, verify prerequisites: app registered at `https://open.nhanh.vn` (need `appId` + `secretKey`), business has enabled Open API in Nhanh Settings > General, and `accessToken` obtained via OAuth flow.
2. **If rate limit hit (`ERR_429`)** — STOP. Wait `data.lockedSeconds`. Never circumvent with multiple apps.
3. **If `ERR_INVALID_ACCESS_TOKEN`** — STOP. Re-run OAuth flow.
4. **If `ERR_BUSINESS_NOT_ENABLE_API`** — STOP. User must toggle API access in settings.
5. **If `ERR_403`** — STOP. Re-authorize with correct permissions.
6. POS endpoints use `https://pos.open.nhanh.vn/v3.0/*`. Vpage endpoints use `https://vpage.open.nhanh.vn/v3.0/*`. Never mix domains.
7. For full mental model, decision tree, and working recipes, read `references/REFERENCE.md`.

## Commands / API Usage

### Authentication

| Step | Endpoint | Method |
|------|----------|--------|
| 1. Get accessCode | `https://nhanh.vn/oauth?version=API_VERSION&appId={}&returnLink={}` | Browser redirect |
| 2. Exchange for token | `POST /v3.0/app/getaccesstoken?appId={}` | Body: `{accessCode, secretKey}` |
| 3. Check token | `POST /v3.0/app/checkaccesstoken?appId={}&businessId={}` | Header: `Authorization`, Body: `{secretKey}` |

### POS Endpoints (`https://pos.open.nhanh.vn/v3.0/`)

| Category | Endpoint | Notes |
|----------|----------|-------|
| **Business** | `business/depot` | Warehouse list, cache 24h |
| | `business/user` | Staff list |
| | `business/department` | Department list |
| | `business/supplier` | Supplier list |
| | `business/addsupplier` | Add supplier |
| **Product** | `product/list` | Max 100/page, use updatedAtFrom/To |
| | `product/add` | Array, max 100 products |
| | `product/edit` | Single object, requires `id` |
| | `product/detail` | Full product info |
| | `product/inventory` | Lighter than product/list |
| | `product/category` | Cache 24h |
| | `product/internalcategory` | Cache 24h |
| | `product/brand` | |
| | `product/unit` | Multi-unit products |
| | `product/batch` | Batch-tracked products |
| | `product/tags` | |
| | `product/combo` | Combo products |
| | `product/imei` | IMEI list |
| | `product/imeihistory` | IMEI history |
| | `product/imeisold` | Sold IMEI |
| | `product/expire` | Expiring products |
| | `product/gift` | Gift products |
| | `product/externalimage` | External images |
| | `product/supplierproduct` | Supplier's products |
| **Order** | `order/list` | 31-day window, max 100/page |
| | `order/add` | Full order creation |
| | `order/edit` | Update order info/carrier/payment |
| | `order/cancelcarrier` | Cancel shipping |
| | `order/history` | Operation history |
| | `order/tags` | Order tags |
| | `order/addcomplain` | Add complaint |
| | `order/source` | Order sources |
| **Shipping** | `shipping/location` | City/District/Ward, cache 24h |
| | `shipping/fee` | Calculate shipping fees |
| | `shipping/carrier` | GET, cache 24h |
| **Customer** | `customer/list` | Max 100/page |
| | `customer/add` | Array, max 100 |
| | `customer/tags` | Customer tags |
| **Bill** | `bill/list` | 31-day window |
| | `bill/retail` | Retail bill list |
| | `bill/addretail` | Max 100 products |
| | `bill/imexs` | Import/export summary |
| | `bill/draftlist` | Draft bills |
| | `bill/draftproducts` | Draft bill products |
| **Inventory** | `inventory/importsupplier` | Supplier import |
| | `inventory/exportsupplier` | Supplier export |
| | `inventory/importother` | Other import |
| | `inventory/exportother` | Other export |
| | `inventory/archive` | Inventory archive |
| **Accounting** | `accounting/transaction` | Max 100/page |
| | `accounting/debts` | Customer debts |
| | `accounting/account` | Account list |
| **Promotion** | `promotion/batch` | Coupon batch list |
| | `promotion/batchadd` | Add batch |
| | `promotion/batchincreasecode` | Increase codes |
| | `promotion/couponcode` | Coupon codes |
| | `promotion/couponproduct` | Coupon products |
| | `promotion/couponupdate` | Update coupon |
| **E-commerce** | `ecom/shop` | Connected shops |
| | `ecom/return` | Return/refund list |
| **Zalo** | `zalo/sendzns` | Deprecated, use sendzbs |
| | `zalo/sendzbs` | Send ZBS message |

### Vpage Endpoints (`https://vpage.open.nhanh.vn/v3.0/`)

| Category | Endpoint | Notes |
|----------|----------|-------|
| **Page** | `page/list` | Page list |
| **User** | `user/list` | User list |
| **Conversation** | `conversation/list` | Max 50/page |
| | `conversation/message/list` | Messages in conversation |
| | `conversation/reply` | Send reply |
| | `conversation/tags` | Conversation tags |
| | `conversation/tag/update` | Update tags |
| | `conversation/order_iframe` | Order iframe |
| **Customer** | `customer/list` | Vpage customers |
| **Marketing** | `marketing/metasendcapi` | Meta Conversion API |
| | `marketing/adaccountlist` | Ad accounts |
| | `marketing/fmmcampaignlist` | FMM campaigns |
| | `marketing/topiclist` | Topics |
| | `marketing/customaudiencelist` | Audiences |
| | `marketing/customaudiencecreate` | Create audience |
| | `marketing/customaudienceaddsubscriber` | Add subscribers |
| | `marketing/fbuploadimage` | Upload FB image |
| | `marketing/fmmcampaigncreate` | Create campaign |
| | `marketing/fmmcampaignresend` | Resend campaign |
| **Report** | `bao-cao` | Reports |
| | `bao-cao/meticapireport` | Meta CAPI report |

### Common Error Codes

| errorCode | Meaning | Action |
|---|---|---|
| ERR_INVALID_APP_ID | Bad appId | Check app settings |
| ERR_INVALID_ACCESS_TOKEN | Bad/expired token | Re-authorize |
| ERR_INVALID_VERSION | v2 token on v3 API | Get v3 token |
| ERR_INVALID_BUSINESS_ID | Bad businessId | Check businessId |
| ERR_INVALID_DEPOT_ID | User didn't select warehouse | Re-authorize with correct depots |
| ERR_EXCEEDED_RATE_LIMIT | Rate limit hit | Wait lockedSeconds |
| ERR_BUSINESS_NOT_ENABLE_API | API not enabled | User toggles in settings |
| ERR_INVALID_FORM_FIELDS | Field errors | Check `messages` object |
| ERR_INVALID_DATA | Bad JSON | Validate JSON |
| ERR_403 | No permission | Re-authorize with permissions |
| ERR_429 | Rate limit | Wait, don't retry immediately |

## Discovered Pages

All 142 API documentation pages scraped from `https://apidocs.nhanh.vn/v3`:

### Getting Started
- https://apidocs.nhanh.vn/v3
- https://apidocs.nhanh.vn/v3/general/dieukhoan.md
- https://apidocs.nhanh.vn/v3/general/intro.md
- https://apidocs.nhanh.vn/v3/general/quydinh.md
- https://apidocs.nhanh.vn/v3/general/rateLimit.md

### POS — App
- https://apidocs.nhanh.vn/v3/pos/app/getaccesstoken.md
- https://apidocs.nhanh.vn/v3/pos/app/checkaccesstoken.md

### POS — Business
- https://apidocs.nhanh.vn/v3/pos/business/depot.md
- https://apidocs.nhanh.vn/v3/pos/business/user.md
- https://apidocs.nhanh.vn/v3/pos/business/department.md
- https://apidocs.nhanh.vn/v3/pos/business/supplier.md
- https://apidocs.nhanh.vn/v3/pos/business/addsupplier.md

### POS — Product
- https://apidocs.nhanh.vn/v3/pos/product/list.md
- https://apidocs.nhanh.vn/v3/pos/product/add.md
- https://apidocs.nhanh.vn/v3/pos/product/edit.md
- https://apidocs.nhanh.vn/v3/pos/product/detail.md
- https://apidocs.nhanh.vn/v3/pos/product/inventory.md
- https://apidocs.nhanh.vn/v3/pos/product/category.md
- https://apidocs.nhanh.vn/v3/pos/product/internalcategory.md
- https://apidocs.nhanh.vn/v3/pos/product/brand.md
- https://apidocs.nhanh.vn/v3/pos/product/unit.md
- https://apidocs.nhanh.vn/v3/pos/product/batch.md
- https://apidocs.nhanh.vn/v3/pos/product/tags.md
- https://apidocs.nhanh.vn/v3/pos/product/combo.md
- https://apidocs.nhanh.vn/v3/pos/product/imei.md
- https://apidocs.nhanh.vn/v3/pos/product/imeihistory.md
- https://apidocs.nhanh.vn/v3/pos/product/imeisold.md
- https://apidocs.nhanh.vn/v3/pos/product/expire.md
- https://apidocs.nhanh.vn/v3/pos/product/gift.md
- https://apidocs.nhanh.vn/v3/pos/product/externalimage.md
- https://apidocs.nhanh.vn/v3/pos/product/supplierproduct.md

### POS — Order
- https://apidocs.nhanh.vn/v3/pos/order/list.md
- https://apidocs.nhanh.vn/v3/pos/order/add.md
- https://apidocs.nhanh.vn/v3/pos/order/edit.md
- https://apidocs.nhanh.vn/v3/pos/order/cancelcarrier.md
- https://apidocs.nhanh.vn/v3/pos/order/history.md
- https://apidocs.nhanh.vn/v3/pos/order/tags.md
- https://apidocs.nhanh.vn/v3/pos/order/addcomplain.md
- https://apidocs.nhanh.vn/v3/pos/order/source.md

### POS — Shipping
- https://apidocs.nhanh.vn/v3/pos/shipping/location.md
- https://apidocs.nhanh.vn/v3/pos/shipping/fee.md
- https://apidocs.nhanh.vn/v3/pos/shipping/carrier.md

### POS — Customer
- https://apidocs.nhanh.vn/v3/pos/customer/list.md
- https://apidocs.nhanh.vn/v3/pos/customer/add.md
- https://apidocs.nhanh.vn/v3/pos/customer/tags.md

### POS — Bill
- https://apidocs.nhanh.vn/v3/pos/bill/list.md
- https://apidocs.nhanh.vn/v3/pos/bill/retail.md
- https://apidocs.nhanh.vn/v3/pos/bill/addretail.md
- https://apidocs.nhanh.vn/v3/pos/bill/imexs.md
- https://apidocs.nhanh.vn/v3/pos/bill/draftlist.md
- https://apidocs.nhanh.vn/v3/pos/bill/draftproducts.md

### POS — Inventory
- https://apidocs.nhanh.vn/v3/pos/inventory/importsupplier.md
- https://apidocs.nhanh.vn/v3/pos/inventory/exportsupplier.md
- https://apidocs.nhanh.vn/v3/pos/inventory/importother.md
- https://apidocs.nhanh.vn/v3/pos/inventory/exportother.md
- https://apidocs.nhanh.vn/v3/pos/inventory/archive.md

### POS — Accounting
- https://apidocs.nhanh.vn/v3/pos/accounting/transaction.md
- https://apidocs.nhanh.vn/v3/pos/accounting/debts.md
- https://apidocs.nhanh.vn/v3/pos/accounting/account.md

### POS — Promotion
- https://apidocs.nhanh.vn/v3/pos/promotion/batch.md
- https://apidocs.nhanh.vn/v3/pos/promotion/batchadd.md
- https://apidocs.nhanh.vn/v3/pos/promotion/batchincreasecode.md
- https://apidocs.nhanh.vn/v3/pos/promotion/couponcode.md
- https://apidocs.nhanh.vn/v3/pos/promotion/couponproduct.md
- https://apidocs.nhanh.vn/v3/pos/promotion/couponupdate.md

### POS — E-commerce
- https://apidocs.nhanh.vn/v3/pos/ecom/shop.md
- https://apidocs.nhanh.vn/v3/pos/ecom/return.md
- https://apidocs.nhanh.vn/v3/pos/ecom/product.md
- https://apidocs.nhanh.vn/v3/pos/ecom/order.md
- https://apidocs.nhanh.vn/v3/pos/ecom/productCategory.md
- https://apidocs.nhanh.vn/v3/pos/ecom/priceCategory.md
- https://apidocs.nhanh.vn/v3/pos/ecom/comment.md
- https://apidocs.nhanh.vn/v3/pos/ecom/message.md
- https://apidocs.nhanh.vn/v3/pos/ecom/account.md
- https://apidocs.nhanh.vn/v3/pos/ecom/disconnect.md
- https://apidocs.nhanh.vn/v3/pos/ecom/webhook.md
- https://apidocs.nhanh.vn/v3/pos/ecom/orderHistory.md

### POS — Zalo
- https://apidocs.nhanh.vn/v3/pos/zalo/sendzns.md
- https://apidocs.nhanh.vn/v3/pos/zalo/sendzbs.md
- https://apidocs.nhanh.vn/v3/pos/zalo/orderZalo.md

### POS — Webhook
- https://apidocs.nhanh.vn/v3/pos/webhook/general.md

### POS — Model Constants
- https://apidocs.nhanh.vn/v3/pos/model/product.md
- https://apidocs.nhanh.vn/v3/pos/model/order.md
- https://apidocs.nhanh.vn/v3/pos/model/inventory.md
- https://apidocs.nhanh.vn/v3/pos/model/accounting.md
- https://apidocs.nhanh.vn/v3/pos/model/customer.md
- https://apidocs.nhanh.vn/v3/pos/model/ecom.md
- https://apidocs.nhanh.vn/v3/pos/model/conversation.md
- https://apidocs.nhanh.vn/v3/pos/model/supplier.md
- https://apidocs.nhanh.vn/v3/pos/model/shipping.md
- https://apidocs.nhanh.vn/v3/pos/model/promotion.md

### Vpage — Page
- https://apidocs.nhanh.vn/v3/vpage/page/list.md

### Vpage — User
- https://apidocs.nhanh.vn/v3/vpage/user/list.md

### Vpage — Customer
- https://apidocs.nhanh.vn/v3/vpage/customer/list.md
- https://apidocs.nhanh.vn/v3/vpage/customer/detail.md
- https://apidocs.nhanh.vn/v3/vpage/customer/add.md
- https://apidocs.nhanh.vn/v3/vpage/customer/edit.md
- https://apidocs.nhanh.vn/v3/vpage/customer/tags.md

### Vpage — Conversation
- https://apidocs.nhanh.vn/v3/vpage/conversation/list.md
- https://apidocs.nhanh.vn/v3/vpage/conversation/messageList.md
- https://apidocs.nhanh.vn/v3/vpage/conversation/reply.md
- https://apidocs.nhanh.vn/v3/vpage/conversation/tags.md
- https://apidocs.nhanh.vn/v3/vpage/conversation/updateTag.md
- https://apidocs.nhanh.vn/v3/vpage/conversation/psid.md
- https://apidocs.nhanh.vn/v3/vpage/conversation/orderIframe.md
- https://apidocs.nhanh.vn/v3/vpage/conversation/facebookMessage.md
- https://apidocs.nhanh.vn/v3/vpage/conversation/zaloMessage.md
- https://apidocs.nhanh.vn/v3/vpage/conversation/model.md

### Vpage — Shipping
- https://apidocs.nhanh.vn/v3/vpage/shipping/carrier.md
- https://apidocs.nhanh.vn/v3/vpage/shipping/fee.md
- https://apidocs.nhanh.vn/v3/vpage/shipping/location.md

### Vpage — Order
- https://apidocs.nhanh.vn/v3/vpage/order/add.md
- https://apidocs.nhanh.vn/v3/vpage/order/cancelCarrier.md
- https://apidocs.nhanh.vn/v3/vpage/order/edit.md
- https://apidocs.nhanh.vn/v3/vpage/order/getOrder.md
- https://apidocs.nhanh.vn/v3/vpage/order/history.md
- https://apidocs.nhanh.vn/v3/vpage/order/list.md

### Vpage — Product
- https://apidocs.nhanh.vn/v3/vpage/product/add.md
- https://apidocs.nhanh.vn/v3/vpage/product/assign.md
- https://apidocs.nhanh.vn/v3/vpage/product/detail.md
- https://apidocs.nhanh.vn/v3/vpage/product/edit.md
- https://apidocs.nhanh.vn/v3/vpage/product/list.md
- https://apidocs.nhanh.vn/v3/vpage/product/model.md

### Vpage — Marketing
- https://apidocs.nhanh.vn/v3/vpage/marketing/metasendcapi.md
- https://apidocs.nhanh.vn/v3/vpage/marketing/adaccountlist.md
- https://apidocs.nhanh.vn/v3/vpage/marketing/fmmsendcapi.md
- https://apidocs.nhanh.vn/v3/vpage/marketing/fmmcampaignlist.md
- https://apidocs.nhanh.vn/v3/vpage/marketing/topiclist.md
- https://apidocs.nhanh.vn/v3/vpage/marketing/customaudiencelist.md
- https://apidocs.nhanh.vn/v3/vpage/marketing/customaudiencecreate.md
- https://apidocs.nhanh.vn/v3/vpage/marketing/customaudienceaddsubscriber.md
- https://apidocs.nhanh.vn/v3/vpage/marketing/customaudiencedeletesubscriber.md
- https://apidocs.nhanh.vn/v3/vpage/marketing/customaudienceupdate.md
- https://apidocs.nhanh.vn/v3/vpage/marketing/fbuploadimage.md
- https://apidocs.nhanh.vn/v3/vpage/marketing/fmmcampaigncreate.md
- https://apidocs.nhanh.vn/v3/vpage/marketing/fmmcampaignresend.md

### Vpage — Report
- https://apidocs.nhanh.vn/v3/vpage/bao-cao/meticapireport.md
- https://apidocs.nhanh.vn/v3/vpage/bao-cao/conversionapireport.md

### Vpage — Payment
- https://apidocs.nhanh.vn/v3/vpage/payment/init.md

### Vpage — Model Constants
- https://apidocs.nhanh.vn/v3/vpage/model/conversation.md
- https://apidocs.nhanh.vn/v3/vpage/model/order.md
- https://apidocs.nhanh.vn/v3/vpage/model/product.md

## Source

- Original Source URL: https://apidocs.nhanh.vn/v3
- Final Source URL: https://apidocs.nhanh.vn/v3
- Content: 142 pages scraped from Nhanh.vn Open API v3.0 documentation
- Pipeline: Individual page fetch with `.md` suffix convention
- Generated: 2026-05-24

## Source Excerpts

> NhanhAPI version 3.0. Sau khi lấy được accessToken, bạn có thể bắt đầu gọi các API. Mỗi service của Nhanh sẽ có các tên miền riêng: POS (`pos.open.nhanh.vn`), Vpage (`vpage.open.nhanh.vn`).

> Nếu param type có dấu * là bắt buộc (required), nếu không có là không bắt buộc (optional). ID app của bạn truyền lên link API. ID doanh nghiệp trên Nhanh.vn truyền lên link API. Access token của bạn truyền lên Headers.

> Rate Limit là số lệnh gọi API mà ứng dụng của bạn có thể thực hiện trong khoảng thời gian nhất định. Mức mặc định là 150 requests / 30 giây. Rate Limit được kết hợp từ appId + businessId + API URL. Nếu cố tình dùng nhiều ứng dụng để gọi liên tục API, hệ thống sẽ khóa toàn bộ các ứng dụng.

> Khuyến cáo: Bạn cần lưu dữ liệu ở hệ thống của bên bạn, cập nhật dữ liệu mới từ webhooks. Khi gọi API chỉ nên lấy các dữ liệu có thay đổi, không lấy toàn bộ dữ liệu cũ. Các API có hỗ trợ lọc theo updatedAtFrom - updatedAtTo.

> Bật webhook ở Ứng dụng → Sửa ứng dụng → Webhooks. Chọn Webhooks version 3.0. Khi nhận request, hệ thống gửi POST với header Authorization là verify token. Nếu chậm hoặc không phải 200, webhook được gửi lại tối đa 3 lần.

> Hai loại kết nối vận chuyển: sendCarrierType=1 dùng bảng giá của Nhanh. sendCarrierType=2 dùng tài khoản riêng của shop.

> Paginator: Khi gọi API, bạn có thể truyền thêm paginator để lấy các dữ liệu phân trang. Số lượng bản ghi trên 1 trang mặc định tối đa không quá 100. Nếu response không trả về next, hoặc next bị NULL, nghĩa là đã hết dữ liệu.

> Các mã lỗi phổ biến: ERR_INVALID_ACCESS_TOKEN (token không hợp lệ), ERR_EXCEEDED_RATE_LIMIT (vượt quá giới hạn), ERR_BUSINESS_NOT_ENABLE_API (doanh nghiệp chưa mở API), ERR_403 (token không có quyền), ERR_429 (vượt quá rate limit).
