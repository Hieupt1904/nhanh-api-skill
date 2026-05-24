---
name: nhanh-api-v3-webhooks
description: Webhook setup, event payloads, retry behavior, and failure handling for Nhanh.vn API v3.0. Use this when implementing webhook receivers, debugging missed events, or understanding webhook data structures.
---

# Nhanh.vn API v3.0 — Webhooks

## Cài đặt (Setup)

1. Đăng ký ứng dụng tại `https://open.nhanh.vn`
2. Bật "Bật webhooks" trong cài đặt ứng dụng (Ứng dụng → Sửa ứng dụng → Webhooks)
3. Nhập **Webhooks callback URL** — **phải dùng HTTPS, trả HTTP 200, hỗ trợ POST**
4. Đặt **Webhooks verify token** — 16-128 ký tự, chữ và số
5. Chọn **Webhooks version 3.0**
6. Chọn các sự kiện muốn nhận và lưu lại

## Request Format (Định dạng request)

Callback của bạn nhận được:

**Method:** POST

**Headers:**
- `Content-Type: application/json`
- `Authorization: APP_WEBHOOKS_VERIFY_TOKEN`

**Body:**
```json
{
    "event": "eventName",
    "businessId": 10000,
    "data": {}
}
```

## Retry Behavior (Xử lý lỗi và gửi lại)

- Nếu response chậm hoặc HTTP code != 200, webhook được **gửi lại tối đa 3 lần**
- Ứng dụng có nhiều lỗi sẽ bị **ưu tiên thấp hơn**, gây trễ delivery
- Nếu tỷ lệ thành công thấp: hệ thống kiểm tra qua `webhooksEnabled` → tắt webhook → **khóa ứng dụng**
- Ứng dụng bị khóa cần gửi email đến `dev@nhanh.vn`

**Khuyến cáo:** Lưu dữ liệu webhook ngay lập tức, trả HTTP 200, xử lý sau bằng cronjob.

## Lưu ý quan trọng (Important Notes)

- Webhook chỉ bắn cho **dữ liệu mới**; sự kiện từ trước khi ứng dụng được cấp quyền hoặc bật webhook sẽ **không được gửi lại**
- Không để URL callback bị lỗi hoạt động — lỗi có thể gây tắt webhook hoặc khóa ứng dụng
- Sự kiện `webhooksEnabled` được gửi khi cài đặt là để kiểm tra URL callback có hoạt động
- Ứng dụng phải có quyền **Danh sách sản phẩm** để nhận webhook sản phẩm/tồn kho
- Ứng dụng phải có quyền **Danh sách đơn hàng** để nhận webhook đơn hàng

---

## Events (Các sự kiện)

| Event | Description | Tiếng Việt | Data |
|---|---|---|---|
| `webhooksEnabled` | Webhooks enabled or health check | Bật webhook hoặc kiểm tra sức khỏe | `{}` |
| `appUninstalled` | Business removed app | Doanh nghiệp gỡ ứng dụng | `{}` |
| `productAdd` | New product created | Thêm sản phẩm mới | Full product object |
| `productUpdate` | Product updated | Cập nhật sản phẩm | Full product object |
| `productDelete` | Products deleted | Xóa sản phẩm | `[id, id, ...]` |
| `inventoryChange` | Inventory changed | Thay đổi tồn kho | Array of product inventory objects |
| `orderAdd` | New order created | Thêm đơn hàng mới | Full order object |
| `orderUpdate` | Order updated | Cập nhật đơn hàng | Full order object |
| `orderDelete` | Orders deleted | Xóa đơn hàng | `[id, id, ...]` |
| `orderPartialReturn` | Partial return/restock for marketplace orders | Trả hàng một phần (sàn TMĐT) | Full order object with `originalOrder` |

---

## Product Webhooks (Webhook sản phẩm)

### productAdd / productUpdate

Cấu trúc data giống với response của API danh sách sản phẩm:

```json
{
    "event": "productAdd",
    "businessId": 10000,
    "data": {
        "id": 123,
        "parentId": -1,
        "code": "SP001",
        "barcode": "8938505999001",
        "name": "Product Name",
        "otherName": "",
        "status": "2",
        "vat": 10,
        "countryName": "Vietnam",
        "description": "Short description",
        "content": "Full HTML content",
        "updatedAt": 1700000000,
        "createdAt": 1700000000,
        "category": {"id": 1, "code": "CAT01", "name": "Category"},
        "internalCategory": {"id": 1, "code": "IC01", "name": "Internal Cat"},
        "prices": {
            "retail": 189000,
            "import": 100000,
            "old": 200000,
            "wholesale": 150000,
            "avgCost": 95000
        },
        "images": {
            "avatar": "path/to/avatar.jpg",
            "others": ["path/to/img1.jpg", "path/to/img2.jpg"]
        },
        "warranty": {"month": 12, "phone": "1900xxxx", "address": "123 Street"},
        "brand": {"id": 1, "name": "Brand Name"},
        "type": {"id": 1, "name": "Regular"},
        "shipping": {"length": 10, "width": 5, "height": 3, "weight": 200},
        "units": {
            "name": "Piece",
            "list": [{"id": 1, "name": "Box", "quantity": 10, "price": {"retail": 1800000, "import": 950000, "wholesale": 1400000}}]
        },
        "combos": [{"id": 1, "code": "COMBO01", "name": "Combo Pack", "quantity": 2}],
        "inventory": {
            "remain": 100,
            "shipping": 5,
            "damaged": 2,
            "holding": 3,
            "transfering": 0,
            "available": 90,
            "warranty": {"remain": 1, "holding": 0},
            "depots": [{
                "id": 31010,
                "remain": 50,
                "shipping": 3,
                "damaged": 1,
                "holding": 2,
                "transfering": 0,
                "available": 44,
                "warranty": {"remain": 1, "holding": 0}
            }]
        },
        "attributes": [{"id": 1, "name": "Color", "value": "Red"}],
        "suppliers": {"id": 1, "name": "Supplier A", "mobile": "0912345678"},
        "videos": [{"title": "Demo", "src": "https://youtube.com/watch?v=xxx"}],
        "branchPrices": [{"branch": {"id": 1, "name": "Branch A"}, "price": 189000, "wholesalePrice": 150000}],
        "childs": []
    }
}
```

### productDelete

```json
{
    "event": "productDelete",
    "businessId": 10000,
    "data": [100, 101]
}
```

---

## Inventory Webhooks (Webhook tồn kho)

### inventoryChange

Nhiều sản phẩm có thể được **gộp trong một webhook** khi sự kiện xảy ra gần nhau. Webhook tồn kho combo bao gồm cả combo và sản phẩm riêng lẻ.

```json
{
    "event": "inventoryChange",
    "businessId": 10000,
    "data": [
        {
            "id": 123,
            "typeId": 1,
            "code": "SP001",
            "remain": 100,
            "shipping": 5,
            "damaged": 2,
            "holding": 3,
            "transfering": 0,
            "available": 90,
            "warranty": {
                "remain": 1,
                "holding": 0
            },
            "depots": [
                {
                    "id": 31010,
                    "remain": 50,
                    "shipping": 3,
                    "damaged": 1,
                    "holding": 2,
                    "transfering": 0,
                    "available": 44,
                    "warranty": {
                        "remain": 1,
                        "holding": 0
                    }
                }
            ]
        }
    ]
}
```

---

## Order Webhooks (Webhook đơn hàng)

### orderAdd / orderUpdate

Cấu trúc data giống với response của API danh sách đơn hàng:

```json
{
    "event": "orderAdd",
    "businessId": 10000,
    "data": {
        "info": {
            "id": 14903497,
            "depotId": 31010,
            "pickupDepotId": 31010,
            "type": 1,
            "status": 54,
            "createdBy": {"id": 2054197, "name": "Admin"},
            "sale": {"id": 2054197, "name": "Sales Staff"},
            "technicalStaff": {"id": 0, "name": ""},
            "customerCare": {"id": 0, "name": ""},
            "createdAt": 1700000000,
            "updatedAt": 1700000000,
            "confirmedAt": 0,
            "packedAt": 0,
            "description": "Customer note",
            "privateDescription": "Internal note",
            "trackingUrl": "https://nhanh.vn/order/tracking/xxx"
        },
        "channel": {
            "appOrderId": "MY-ORDER-001",
            "appShopId": "",
            "appShopName": "",
            "saleChannel": 10,
            "trafficSource": {"id": 1, "name": "API"},
            "facebook": {"pageId": "", "conversationId": "", "adId": 0, "postId": ""},
            "utmCampaign": "",
            "domain": ""
        },
        "shippingAddress": {
            "id": "20184482",
            "name": "Nguyen Van A",
            "mobile": "0912345678",
            "email": "",
            "address": "170 La Thanh",
            "cityId": 254,
            "districtId": 321,
            "wardId": 1116,
            "locationVersion": "v1"
        },
        "products": [
            {
                "id": 1231281071,
                "typeId": 1,
                "code": "SP001",
                "name": "Product Name",
                "avatar": "path/to/img.jpg",
                "weight": 200,
                "quantity": 2,
                "price": 189000,
                "originalPrice": 189000,
                "discount": 0,
                "available": 90,
                "avgCost": 95000,
                "vat": {"value": 10, "amount": 37800},
                "description": "",
                "imei": {"id": 0, "code": ""},
                "batch": {"id": 0, "name": "", "manufactureDate": "", "expiredDate": ""},
                "combos": [],
                "unit": {"id": 0, "name": "", "quantity": 0},
                "gifts": []
            }
        ],
        "carrier": {
            "id": 2,
            "name": "Viettel Post",
            "orderPackageSize": {"height": 0, "merge": 0, "length": 0, "weight": 400, "width": 0},
            "service": {"id": 1, "name": "Standard", "code": "STD"},
            "carrierCode": "",
            "isPartDelivery": 0,
            "sendCarrier": {"type": 0, "date": ""},
            "deliveryDate": "",
            "weight": 400,
            "shipFee": 30000,
            "codFee": 0,
            "declaredFee": 0,
            "returnFee": 0,
            "customerShipFee": 30000
        },
        "payment": {
            "couponCode": "",
            "credit": {"amount": 0, "accountId": 0, "code": ""},
            "deposit": {"amount": 0, "accountId": 0},
            "discount": {"type": "", "amount": 0},
            "transfer": {"amount": 100000, "accountId": 263475},
            "usedPoints": {"points": 0, "amount": 0},
            "vat": {"type": "", "value": 0, "amount": 0, "taxCode": "", "taxDate": ""}
        }
    }
}
```

### orderDelete

```json
{
    "event": "orderDelete",
    "businessId": 10000,
    "data": [12345, 12346]
}
```

### orderPartialReturn

Giống orderAdd/orderUpdate nhưng có thêm `originalOrder`:

```json
{
    "event": "orderPartialReturn",
    "businessId": 10000,
    "data": {
        "...": "...same as order object...",
        "originalOrder": {
            "id": 14903497,
            "channel": {
                "appOrderId": "ORIGINAL-ORDER-001",
                "appShopId": "SHOP-001",
                "saleChannel": 42
            }
        }
    }
}
```

---

## Implementation Checklist (Danh sách kiểm tra triển khai)

- [ ] Callback URL dùng HTTPS và trả HTTP 200
- [ ] Kiểm tra verify token trong header `Authorization`
- [ ] Lưu dữ liệu webhook ngay (không xử lý inline)
- [ ] Trả response trong 2-3 giây
- [ ] Xử lý bất đồng bộ bằng cronjob hoặc queue
- [ ] Xử lý sự kiện trùng lặp (sự kiện có thể được gửi lại)
- [ ] Ghi log lỗi khi xử lý webhook thất bại
- [ ] Giám sát tỷ lệ delivery webhook thành công
