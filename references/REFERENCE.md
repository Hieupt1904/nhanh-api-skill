# Nhanh.vn Open API v3.0 — Full Reference

> This file is the source of truth for the nhanh-api-v3 skill. Read deeper endpoint schemas in `endpoints.md`, model constants in `constants.md`, and webhook payloads in `webhooks.md`.

## Mental Model (Mô hình tư duy)

1. **Mọi request đều là POST** (trừ `shipping/carrier` là GET với body rỗng). URL chứa `appId` và `businessId` dưới dạng query params. Header chứa `Authorization: {accessToken}`. Body chứa filters/payload dạng JSON.

2. **Phân trang dựa trên cursor.** Response trả về `paginator.next` — truyền lại chính xác nguyên cấu trúc trong request tiếp theo. Nếu `next` là null/hết dữ liệu. Nếu số bản ghi ít hơn `size` nhưng vẫn có `next`, vẫn còn dữ liệu ở trang sau.

3. **Giới hạn cửa sổ 31 ngày.** API danh sách đơn hàng và hóa đơn chỉ trả về dữ liệu trong phạm vi 31 ngày. Không có filter ngày, mặc định lấy 31 ngày gần nhất. Dùng `createdAtFrom`/`createdAtTo` hoặc `updatedAtFrom`/`updatedAtTo` để giới hạn.

4. **Webhooks > Polling.** Lưu dữ liệu local, dùng webhook để cập nhật real-time, dùng `updatedAtFrom`/`updatedAtTo` cho đồng bộ tăng dần. Quét toàn bộ tốn kém và bị giới hạn tốc độ.

5. **Hai loại kết nối vận chuyển.** `sendCarrierType=1` dùng bảng giá chung của Nhanh (cần `serviceId`). `sendCarrierType=2` dùng tài khoản riêng của shop (cần `serviceCode`, `accountId`). Phải biết doanh nghiệp dùng loại nào trước khi gọi API vận chuyển/đơn hàng.

6. **Body sản phẩm là mảng, body sửa là đơn.** `product/add` nhận mảng tối đa 100 sản phẩm. `product/edit` nhận một đối tượng sản phẩm. Sự không nhất quán này là theo thiết kế.

---

## Critical Rules (Quy tắc quan trọng)

1. **Cache dữ liệu tĩnh 24h.** Kho hàng, địa chỉ, hãng vận chuyển, danh mục, thương hiệu ít thay đổi. Cache với TTL 24h để tiết kiệm budget giới hạn tốc độ.

2. **Luôn truyền `paginator.next` đúng nguyên cấu trúc từ response.** Không được flatten hay tái tạo lại.

3. **Dùng `updatedAtFrom`/`updatedAtTo` cho đồng bộ tăng dần.** Lưu timestamp đồng bộ lần cuối, chỉ lấy dữ liệu đã thay đổi. Lưu ý: `updatedAt` của sản phẩm chỉ phản ánh thay đổi thông tin, KHÔNG phản ánh thay đổi tồn kho — dùng webhook tồn kho cho tồn kho.

4. **Sản phẩm IMEI/batch/đơn vị tính cần thêm trường.** Khi thêm đơn hàng hoặc hóa đơn cho sản phẩm theo dõi IMEI, phải có mảng `imeis`. Theo dõi batch: `batchId`. Đơn vị tính: `unitId`.

5. **`appOrderId` là duy nhất trong mỗi appId.** Trùng `appOrderId` trong cùng appId sẽ bị từ chối. Dùng ID đơn hàng từ hệ thống của bạn.

6. **accessCode hết hạn sau 10 phút.** Đổi ngay sau khi user cấp quyền. accessToken tồn tại 1 năm — không có refresh token, phải cấp quyền lại khi hết hạn.

7. **Callback webhook phải trả HTTP 200 ngay.** Lưu dữ liệu webhook, xử lý sau bằng cronjob. Phản hồi chậm sẽ bị gửi lại (tối đa 3 lần) và cuối cùng bị khóa ứng dụng.

---

## Decision Tree (Cây quyết định)

```
START: Bạn cần làm gì?
  │
  ├─ Xác thực / Lấy token ─────────────→ Recipe xác thực (bên dưới)
  │
  ├─ Lấy/Danh sách dữ liệu
  │   ├─ Sản phẩm ─────────────────────→ product/list (dùng updatedAtFrom/To)
  │   ├─ Đơn hàng ─────────────────────→ order/list (cửa sổ 31 ngày!)
  │   ├─ Khách hàng ───────────────────→ customer/list
  │   ├─ Hóa đơn ──────────────────────→ bill/list (cửa sổ 31 ngày!)
  │   ├─ Tồn kho ──────────────────────→ product/inventory (nhẹ hơn product/list)
  │   ├─ Kế toán ──────────────────────→ accounting/transaction
  │   ├─ Coupon ───────────────────────→ promotion/batch → promotion/couponcode
  │   ├─ Gian hàng sàn TMĐT ───────────→ ecom/shop
  │   ├─ Trả hàng sàn TMĐT ───────────→ ecom/return
  │   ├─ Hội thoại (Vpage) ────────────→ conversation/list
  │   └─ Dữ liệu tĩnh (kho/địa chỉ/hãng VC/danh mục/thương hiệu) ─→ cache 24h
  │
  ├─ Tạo/Sửa dữ liệu
  │   ├─ Thêm sản phẩm ────────────────→ product/add (mảng, tối đa 100)
  │   ├─ Sửa sản phẩm ─────────────────→ product/edit (đối tượng đơn)
  │   ├─ Thêm đơn hàng ────────────────→ order/add (info+channel+shipping+carrier+products+payment)
  │   ├─ Sửa đơn hàng ─────────────────→ order/edit (info+carrier+payment)
  │   ├─ Thêm khách hàng ──────────────→ customer/add (mảng, tối đa 100)
  │   ├─ Thêm hóa đơn bán lẻ ──────────→ bill/addretail (tối đa 100 sản phẩm)
  │   ├─ Nhập từ nhà cung cấp ─────────→ inventory/importsupplier
  │   ├─ Nhập khác ────────────────────→ inventory/importother
  │   ├─ Thêm nhà cung cấp ────────────→ business/addsupplier
  │   └─ Gửi tin nhắn Zalo ────────────→ zalo/sendzbs (06:00-22:00 UTC+7)
  │
  ├─ Vận chuyển
  │   ├─ Lấy ID địa chỉ ───────────────→ shipping/location (cache 24h)
  │   ├─ Tính phí ──────────────────────→ shipping/fee
  │   ├─ Danh sách hãng VC ────────────→ shipping/carrier (cache 24h)
  │   └─ Hủy hãng VC ──────────────────→ order/cancelcarrier
  │
  ├─ Marketing (Vpage)
  │   ├─ Gửi sự kiện Meta CAPI ────────→ marketing/metasendcapi
  │   └─ Quản lý đối tượng ────────────→ marketing/customaudience*
  │
  └─ Cập nhật real-time ────────────────→ Cài đặt webhooks (xem webhooks.md)
```

---

## Recipes (Công thức)

### Recipe 1: Luồng xác thực đầy đủ

```bash
# Bước 1: Chuyển hướng user đến trang cấp quyền (trên trình duyệt)
# https://nhanh.vn/oauth?version=API_VERSION&appId=YOUR_APPID&returnLink=https://your-app.com/callback

# Bước 2: User cấp quyền, Nhanh chuyển hướng về returnLink với ?accessCode=XXX

# Bước 3: Đổi accessCode lấy accessToken
curl --location 'https://pos.open.nhanh.vn/v3.0/app/getaccesstoken?appId=YOUR_APPID' \
  --header 'Content-Type: application/json' \
  --data '{"accessCode": "THE_ACCESS_CODE", "secretKey": "YOUR_SECRET_KEY"}'

# Response: {"code": 1, "data": {"accessToken": "...", "expiredAt": 1785603599, "businessId": 110668, ...}}

# Bước 4: Kiểm tra token
curl --location 'https://pos.open.nhanh.vn/v3.0/app/checkaccesstoken?appId=YOUR_APPID&businessId=110668' \
  --header 'Authorization: YOUR_ACCESS_TOKEN' \
  --header 'Content-Type: application/json' \
  --data '{"secretKey": "YOUR_SECRET_KEY"}'
```

### Recipe 2: Đồng bộ tăng dần sản phẩm

```bash
# Đồng bộ lần đầu: lấy tất cả sản phẩm (phân trang)
curl --location 'https://pos.open.nhanh.vn/v3.0/product/list?appId={}&businessId={}' \
  --header 'Authorization: {}' \
  --header 'Content-Type: application/json' \
  --data '{"filters": {}, "paginator": {"size": 100}}'

# Lưu updatedAt lớn nhất từ response. Lần đồng bộ tiếp:
curl --location 'https://pos.open.nhanh.vn/v3.0/product/list?appId={}&businessId={}' \
  --header 'Authorization: {}' \
  --header 'Content-Type: application/json' \
  --data '{"filters": {"updatedAtFrom": 1700000000}, "paginator": {"size": 100}}'

# Phân trang với next:
# Truyền paginator.next từ response trước đúng nguyên cấu trúc
```

### Recipe 3: Tạo đơn hàng với vận chuyển

```bash
# Bước 1: Lấy ID kho hàng
curl --location 'https://pos.open.nhanh.vn/v3.0/business/depot?appId={}&businessId={}' \
  --header 'Authorization: {}' --header 'Content-Type: application/json' --data '{}'

# Bước 2: Lấy ID địa chỉ cho địa chỉ giao hàng
curl --location 'https://pos.open.nhanh.vn/v3.0/shipping/location?appId={}&businessId={}' \
  --header 'Authorization: {}' --header 'Content-Type: application/json' \
  --data '{"filters": {"locationVersion": "v1", "type": "CITY"}}'
# Sau đó lấy quận/huyện: type=DISTRICT, parentId=cityId
# Rồi lấy phường/xã: type=WARD, parentId=districtId

# Bước 3: Tính phí vận chuyển
curl --location 'https://pos.open.nhanh.vn/v3.0/shipping/fee?appId={}&businessId={}' \
  --header 'Authorization: {}' --header 'Content-Type: application/json' \
  --data '{"filters": {"type": 1, "shippingWeight": 2100, "shippingFrom": {"cityId": 254, "districtId": 331, "wardId": 1026, "locationVersion": "v1"}, "shippingTo": {"cityId": 254, "districtId": 331, "wardId": 1120, "locationVersion": "v1"}}}'

# Bước 4: Tạo đơn hàng
curl --location 'https://pos.open.nhanh.vn/v3.0/order/add?appId={}&businessId={}' \
  --header 'Authorization: {}' --header 'Content-Type: application/json' \
  --data '{
    "info": {"depotId": 31010, "type": 1},
    "channel": {"appOrderId": "MY-ORDER-001"},
    "shippingAddress": {"name": "Nguyen Van A", "mobile": "0912345678", "cityId": 254, "districtId": 321, "wardId": 1116, "address": "170 La Thanh", "locationVersion": "v1"},
    "carrier": {"sendCarrierType": 2, "id": 2, "serviceCode": "PHS", "accountId": 26, "customerShipFee": 30000},
    "products": [{"id": 1231281071, "price": 189000, "quantity": 2}],
    "payment": {"transferAmount": 100000, "transferAccountId": 263475}
  }'
```

### Recipe 4: Thêm hóa đơn bán lẻ với hóa đơn điện tử

```bash
curl --location 'https://pos.open.nhanh.vn/v3.0/bill/addretail?appId={}&businessId={}' \
  --header 'Authorization: {}' --header 'Content-Type: application/json' \
  --data '{
    "depotId": 31010,
    "customer": {"name": "Nguyen Van B", "mobile": "0987654321"},
    "products": [{"id": 1231281071, "quantity": 1, "price": 189000}],
    "payment": {"cash": {"accountId": 263475, "value": 189000}},
    "invoice": {"publish": 1}
  }'
```

### Recipe 5: Gửi tin nhắn Zalo ZBS

```bash
curl --location 'https://pos.open.nhanh.vn/v3.0/zalo/sendzbs?appId={}&businessId={}' \
  --header 'Authorization: {}' --header 'Content-Type: application/json' \
  --data '{
    "zbsTemplateId": 365,
    "mobile": "0966669999",
    "zaloOaId": 365897,
    "keywords": {"_TEN_KHACH_HANG_": "Nguyen Van C", "_MA_DON_HANG_": "DH001"}
  }'
# Lưu ý: Bỏ dấu <> khỏi keywords template. Chỉ gửi 06:00-22:00 UTC+7.
```

### Recipe 6: Cài đặt Webhooks

```bash
# 1. Đăng ký ứng dụng tại https://open.nhanh.vn
# 2. Đặt Webhooks callback URL (phải dùng HTTPS, trả 200)
# 3. Đặt Webhooks verify token (16-128 ký tự chữ và số)
# 4. Đăng ký sự kiện: productAdd, productUpdate, productDelete, inventoryChange, orderAdd, orderUpdate, orderDelete

# Callback của bạn nhận:
# POST với headers: Content-Type: application/json, Authorization: YOUR_VERIFY_TOKEN
# Body: {"event": "orderAdd", "businessId": 10000, "data": {...đơn hàng đầy đủ...}}

# QUAN TRỌNG: Lưu dữ liệu webhook ngay, trả 200, xử lý sau bằng cronjob.
```

### Recipe 7: Gửi sự kiện Meta CAPI (Vpage)

```bash
curl --location 'https://vpage.open.nhanh.vn/v3.0/marketing/metasendcapi?appId={}&businessId={}' \
  --header 'Authorization: {}' --header 'Content-Type: application/json' \
  --data '{
    "eventName": "Purchase",
    "conversationId": "conv-123",
    "orderInfo": [{"orderId": "ORD-001", "orderValue": 500000, "shippingFee": 30000, "products": [{"id": "P001", "quantity": 2, "price": 250000, "title": "Product Name"}]}]
  }'
```

---

## Pitfalls (Lỗi thường gặp)

| Symptom | Cause | Fix | Tiếng Việt |
|---------|-------|-----|------------|
| `ERR_429` on every request | Rate limit hit (150 req/30s) | Wait `lockedSeconds`. Store data locally, use webhooks. | Vượt quá giới hạn tốc độ. Chờ `lockedSeconds`. Lưu dữ liệu local, dùng webhook. |
| Inventory counts are 0 | User selected limited warehouses during auth | Check with `checkaccesstoken` which depots are allowed. Re-authorize. | Tồn kho bằng 0. Kiểm tra quyền kho bằng `checkaccesstoken`. Cấp quyền lại. |
| `ERR_INVALID_DATA` on checkaccesstoken | v2.0 token used on v3.0 endpoint | Get new v3.0 token. | Dùng token v2.0 trên API v3.0. Lấy token v3.0 mới. |
| Order list returns empty | Date range outside 31-day window | Pass `createdAtFrom`/`createdAtTo` within 31 days. | Danh sách đơn trống. Truyền `createdAtFrom`/`createdAtTo` trong 31 ngày. |
| Product add returns partial success | Some products failed validation | Check `messages` in response for per-product errors. | Thêm sản phẩm thành công một phần. Kiểm tra `messages` trong response. |
| Webhook events not received | Webhooks disabled due to errors | Check app settings. Ensure callback returns 200 quickly. | Không nhận webhook. Kiểm tra cài đặt app. Đảm bảo callback trả 200 nhanh. |
| Shipping fee API returns no results | Wrong `type` (1 vs 2) | Confirm business's shipping connection type. | API phí vận chuyển không trả kết quả. Xác nhận loại kết nối VC của doanh nghiệp. |
| `ERR_ZBS_PROHIBITED_TIMEFRAME` | Sending outside 06:00-22:00 | Only OTP templates are exempt. | Gửi ngoài giờ 06:00-22:00. Chỉ template OTP được miễn. |
| Zalo keywords not matching | Using `<>` brackets | Strip `<>` from template keywords. | Keywords Zalo không khớp. Bỏ dấu `<>` khỏi keywords. |
| Pagination returns same data | Passing wrong `next` structure | Pass `paginator.next` exactly as returned. | Phân trang trả dữ liệu trùng. Truyền `paginator.next` đúng nguyên cấu trúc. |
| `ERR_INVALID_DEPOT_ID` | Depot not selected during auth | User must re-authorize and select correct warehouses. | Kho không được chọn khi cấp quyền. Cấp quyền lại và chọn đúng kho. |
| Product `updatedAt` didn't change after stock update | `updatedAt` only tracks info changes | Use inventory webhooks for stock changes. | `updatedAt` không thay đổi khi cập nhật tồn kho. Dùng webhook tồn kho. |

---

## Don't (Không nên)

- **Không polling danh sách đơn/sản phẩm liên tục** — dùng webhook + đồng bộ tăng dần với `updatedAtFrom`/`updatedAtTo`.
- **Không gọi `product/list` chỉ để lấy tồn kho** — dùng `product/inventory` (nhẹ hơn).
- **Không hardcode ID địa chỉ/hãng VC/kho hàng** — lấy qua API và cache 24h.
- **Không thử lại ngay sau `ERR_429`** — chờ `lockedSeconds`.
- **Không dùng nhiều ứng dụng để vượt giới hạn tốc độ** — Nhanh sẽ khóa TẤT CẢ ứng dụng.
- **Không chặn callback webhook** — lưu dữ liệu, trả 200, xử lý bất đồng bộ.
- **Không dùng API v2.0** — v2.0 ngừng hỗ trợ 2026-11-30. Dùng v3.0.
- **Không quên `locationVersion`** — luôn chỉ định `v1` (3 cấp) hoặc `v2` (2 cấp) trong địa chỉ giao hàng.
