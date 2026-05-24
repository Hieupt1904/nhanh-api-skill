---
name: nhanh-api-v3-constants
description: Complete model constants for Nhanh.vn API v3.0 — product types, order statuses, sale channels, carriers, inventory modes, accounting types, e-commerce platform IDs, and all enumerated values used across endpoints.
---

# Nhanh.vn API v3.0 — Model Constants

All enumerated values used in request/response fields across Nhanh.vn API endpoints.

---

## Product (Sản phẩm)

### Product Type (`type`) — Loại sản phẩm

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Regular product | Sản phẩm thường |
| 2 | Voucher | Voucher |
| 3 | Measurable product | Cân đo |
| 4 | IMEI product | IMEI |
| 5 | Product bundle | Gói sản phẩm |
| 6 | Service product | Dịch vụ |
| 7 | Tool product | Dụng cụ |
| 8 | Batch product | Bán theo lô |
| 9 | Combo product | Combo |
| 10 | Multi-unit product | Nhiều đơn vị tính |

### Product Status (`status`) — Trạng thái sản phẩm

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | New (offline sales only) | Mới |
| 2 | Selling (online website + offline) | Đang bán |
| 3 | Stopped (hidden everywhere) | Ngừng bán |
| 4 | Out of stock (shown but not orderable) | Hết hàng |

### Price VAT Mode (`priceVatMode`, `importPriceVatMode`) — Kiểu tính VAT

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Price includes VAT | Đã gồm VAT |
| 2 | Price excludes VAT (default) | Chưa gồm VAT |

### Product VAT Special Values (`vat`) — Giá trị VAT đặc biệt

| Value | Description | Tiếng Việt |
|---|---|---|
| -1 | Not taxable | Không chịu thuế |
| -2 | Not declared | Không kê khai nộp thuế |
| -100 | Zero tax | Thuế bằng 0 |
| 0, 5, 8, 10 | Standard VAT percentages | Phần trăm VAT tiêu chuẩn |

---

## Order (Đơn hàng)

### Order Sale Channel (`saleChannel`) — Kênh bán hàng

| Value | Channel | Tiếng Việt |
|---|---|---|
| 1 | Admin | Quản trị |
| 2 | Website | Website |
| 10 | API | API |
| 20 | Facebook | Facebook |
| 21 | Instagram | Instagram |
| 41 | Lazada | Lazada |
| 42 | Shopee | Shopee |
| 43 | Sendo | Sendo |
| 45 | Tiki | Tiki |
| 48 | Tiktok Shop | Tiktok Shop |
| 49 | Zalo OA | Zalo OA |
| 50 | Shopee chat | Shopee chat |
| 51 | Lazada chat | Lazada chat |
| 52 | Zalo personal | Zalo cá nhân |

### Order Carrier (`carrier.id`) — Hãng vận chuyển

| Value | Carrier | Tiếng Việt |
|---|---|---|
| 2 | Viettel Post | Viettel Post |
| 5 | Giao hang nhanh (GHN) | Giao hàng nhanh |
| 8 | Giao hang tiet kiem (GHTK) | Giao hàng tiết kiệm |
| 12 | Self delivery | Tự vận chuyển |
| 18 | Ahamove | Ahamove |
| 22 | Vietnam Post | VNPost |
| 24 | JT Express | JT Express |
| 25 | EMS | EMS |
| 26 | Best Express | Best Express |
| 27 | NinjaVan | NinjaVan |
| 28 | SuperShip | SuperShip |
| 29 | SPX (Shopee Express) | SPX |
| 30 | LEX (Lazada Express) | LEX |
| 31 | Grab | Grab |

### Order Type (`type`) — Loại đơn hàng

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Home delivery | Giao hàng tận nhà |
| 2 | In-store purchase | Mua tại quầy |
| 3 | Pre-order | Đặt trước |
| 5 | Gift exchange | Đổi quà |
| 10 | Quote request | Xin báo giá |
| 12 | Product exchange | Đổi sản phẩm |
| 14 | Customer return | Khách trả lại hàng |
| 15 | Warehouse transfer | Hàng chuyển kho |
| 16 | Partial return | Đơn hoàn một phần |
| 17 | Lost item compensation | Đền bù mất hàng |

### Order Status (`status`) — Trạng thái đơn hàng

| Value | Description | Tiếng Việt | Category |
|---|---|---|---|
| 40 | Packed | Đã đóng gói | Processing |
| 42 | Packing | Đang đóng gói | Processing |
| 43 | Awaiting collection | Chờ lấy hàng | Processing |
| 54 | New order | Đơn hàng mới | Pending |
| 55 | Confirming | Đang xác nhận | Pending |
| 56 | Confirmed | Đã xác nhận | Confirmed |
| 57 | Awaiting customer confirmation | Chờ khách xác nhận | Pending |
| 58 | Carrier cancelled | Hãng vận chuyển hủy | Failed |
| 59 | In transit | Đang giao hàng | Shipping |
| 60 | Successful | Thành công | Completed |
| 61 | Failed | Thất bại | Failed |
| 63 | Customer cancelled | Khách hủy | Cancelled |
| 64 | System cancelled | Hệ thống hủy | Cancelled |
| 68 | Out of stock | Hết hàng | Failed |
| 71 | Returning | Đang hoàn | Return |
| 72 | Returned | Đã hoàn | Return |
| 73 | Warehouse change | Chuyển kho | Internal |
| 74 | Return confirmed | Xác nhận hoàn | Return |

### Order Cancellation Reason (`reason`) — Lý do hủy đơn

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Wrong product ordered | Đặt nhầm sản phẩm |
| 2 | High shipping fee | Phí vận chuyển cao |
| 3 | Won't transfer payment | Không chuyển khoản |
| 4 | Duplicate order | Đơn hàng trùng |
| 5 | Can't reach customer | Không liên lạc được khách |
| 6 | Out of stock | Hết hàng |
| 8 | Awaiting transfer | Chờ chuyển khoản |
| 9 | Customer doesn't like product | Khách không thích sản phẩm |
| 10 | Unhappy with delivery staff | Không hài lòng nhân viên giao hàng |
| 11 | Late delivery | Giao hàng chậm |
| 12 | Bought in-store | Mua tại cửa hàng |
| 14 | Wrong recipient address | Sai địa chỉ người nhận |
| 16 | Customer no longer wants to buy | Khách không muốn mua nữa |
| 18 | Other reason | Lý do khác |
| 19 | Can't reach sender | Không liên lạc được người gửi |
| 20 | Sender doesn't sell online/out-of-province | Người gửi không bán online/tỉnh |
| 22 | Sender didn't hand over to carrier | Người gửi chưa giao cho hãng vận chuyển |
| 23 | Carrier late pickup | Hãng vận chuyển lấy hàng chậm |
| 24 | Wrong warehouse address | Sai địa chỉ kho |
| 25 | Carrier lost package | Hãng vận chuyển mất hàng |
| 26 | Sender self-delivering | Người gửi tự giao |
| 29 | Sender not processing order | Người gửi không xử lý đơn |
| 30 | Wrong product price | Sai giá sản phẩm |
| 35 | Customer away (will deliver another day) | Khách vắng nhà (giao ngày khác) |

### Order Step — Operations History (`step`) — Bước thao tác đơn hàng

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Create order | Tạo đơn hàng |
| 2 | Confirm | Xác nhận |
| 3 | Print order | In đơn hàng |
| 4 | Shipping | Giao hàng |
| 6 | Edit order | Sửa đơn hàng |
| 7 | Status change | Thay đổi trạng thái |
| 8 | Send to carrier | Gửi hãng vận chuyển |
| 9 | Update transfer amount | Cập nhật tiền chuyển khoản |
| 10 | Change warehouse | Đổi kho |
| 11 | Add to manifest | Thêm vào bảng kê |
| 12 | Remove from manifest | Xóa khỏi bảng kê |
| 13 | Carrier status update | Cập nhật trạng thái hãng vận chuyển |
| 14 | Change carrier | Đổi hãng vận chuyển |
| 15 | Report carrier cancellation | Báo hủy hãng vận chuyển |
| 16 | Carrier returns tracking code | Hãng vận chuyển trả mã vận đơn |
| 17 | Delete order | Xóa đơn hàng |
| 18 | Return status and weight | Trạng thái hoàn và cân nặng |
| 19 | Add order content | Thêm nội dung đơn hàng |
| 20 | API update order | API cập nhật đơn hàng |
| 21 | Carrier received goods | Hãng vận chuyển nhận hàng |
| 22 | Merge orders | Gộp đơn hàng |
| 23 | Merge orders (error) | Gộp đơn hàng (lỗi) |
| 25 | Send to carrier (error) | Gửi hãng vận chuyển (lỗi) |
| 26 | Change carrier tracking code | Đổi mã vận đơn |
| 27 | Get status from carrier | Lấy trạng thái từ hãng vận chuyển |
| 28 | Status change from handover manifest | Thay đổi trạng thái từ bảng kê giao nhận |
| 29 | Transfer from Tour to manifest | Chuyển từ Tour sang bảng kê |
| 30 | Carrier cancel error | Lỗi hủy hãng vận chuyển |
| 31 | Carrier schedule fetch error | Lỗi lấy lịch trình hãng vận chuyển |
| 32 | Weight exceeded | Vượt quá cân nặng |
| 33 | Reconciliation error | Lỗi đối soát |
| 34 | Import orders | Import đơn hàng |
| 35 | Import order statuses | Import trạng thái đơn hàng |
| 36 | Reconciling | Đang đối soát |
| 37 | Reconciled | Đã đối soát |
| 38 | Create retail invoice | Tạo hóa đơn bán lẻ |
| 39 | Convert to wholesale order | Chuyển đơn sỉ |
| 40 | Warehouse transfer order | Đơn chuyển kho |
| 41 | Copy order | Sao chép đơn hàng |
| 42 | Pack | Đóng gói |
| 43 | Update packing staff | Cập nhật nhân viên đóng gói |
| 44 | Create partial delivery order | Tạo đơn giao một phần |
| 45 | Remove from tour | Xóa khỏi tour |
| 46 | Create payment link | Tạo link thanh toán |
| 47 | Create export slip | Tạo phiếu xuất |
| 48 | Create import slip | Tạo phiếu nhập |
| 49 | Delete export slip | Xóa phiếu xuất |
| 50 | Delete import slip | Xóa phiếu nhập |
| 51 | Send to Vpage | Gửi sang Vpage |
| 52 | Cancel bank transfer pairing | Hủy ghép chuyển khoản |
| 53 | Return to inventory | Trả về tồn kho |
| 54 | Split order | Tách đơn hàng |
| 55 | Multi-point delivery | Giao nhiều điểm |
| 56 | Edit COD | Sửa COD |
| 57 | Update sales staff | Cập nhật nhân viên bán hàng |
| 58 | Create e-invoice | Tạo hóa đơn điện tử |

### Order Allowed Status Updates

From `order/edit`, the `info.status` field only accepts:
- 56 (Confirmed / Đã xác nhận)
- 63 (Customer cancelled / Khách hủy)
- 64 (System cancelled / Hệ thống hủy)
- 60 (Successful / Thành công)
- 72 (Returned / Đã hoàn)

---

## Inventory (Kho hàng / Tồn kho)

### Inventory Type (`type`) — Loại xuất nhập kho

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Import | Nhập kho |
| 2 | Export | Xuất kho |

### Inventory Mode (`mode`) — Chế độ xuất nhập kho

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Delivery | Giao hàng |
| 2 | Retail | Bán lẻ |
| 3 | Warehouse transfer | Chuyển kho |
| 4 | Gift on retail invoice | Quà tặng HĐ bán lẻ |
| 5 | Supplier | Nhà cung cấp |
| 6 | Wholesale | Bán sỉ |
| 8 | Stock check | Kiểm kho |
| 10 | Other | Khác |
| 18 | Gift on order | Quà tặng đơn hàng |

### Inventory Related Type (`related.type`) — Loại liên quan

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Inter-business export sale | Xuất bán liên doanh |
| 2 | Inter-business import | Nhập liên doanh |
| 3 | Gift export for retail invoice | Xuất quà tặng HĐ bán lẻ |
| 4 | Gift export for order | Xuất quà tặng đơn hàng |
| 5 | Gift export for wholesale | Xuất quà tặng bán sỉ |
| 6 | Retail/wholesale return import | Nhập hoàn bán lẻ/sỉ |
| 7 | Warehouse transfer import/export | Xuất/nhập chuyển kho |
| 8 | Combo import/export | Xuất/nhập combo |

---

## Accounting (Kế toán / Bút toán)

### Accounting Type (`type`) — Loại bút toán

| Value | Name | Tiếng Việt |
|---|---|---|
| 1 | Debit (Withdrawal) | Nợ (Rút) |
| 2 | Credit (Deposit) | Có (Nộp) |
| 3 | Receipt | Phiếu thu |
| 4 | Payment | Phiếu chi |
| 5 | Return voucher | Phiếu hoàn |
| 6 | Sales voucher | Phiếu bán hàng |
| 7 | Other | Khác |
| 8 | Import voucher | Phiếu nhập |
| 9 | Export voucher | Phiếu xuất |
| 12 | Carry forward | Chuyển kỳ sau |

### Accounting Mode (`mode`) — Chế độ bút toán

| Value | Name | Tiếng Việt |
|---|---|---|
| 1 | Supplier import | Nhập nhà cung cấp |
| 2 | Supplier return | Trả nhà cung cấp |
| 3 | Sales | Bán hàng |
| 4 | Return | Trả hàng |
| 5 | Wholesale | Bán sỉ |
| 6 | Wholesale return | Trả hàng sỉ |
| 7 | Old device import | Nhập máy cũ |
| 8 | Warranty | Bảo hành |
| 9 | Parts export | Xuất linh kiện |
| 15 | Fund transfer | Chuyển quỹ |
| 20 | Installment accounting | Kế toán trả góp |
| 21 | Opening debt | Dư nợ đầu kỳ |
| 22 | Order | Đơn hàng |
| 23 | Order return | Hoàn đơn hàng |
| 24 | Supplier import VAT | Nhập NCC có VAT |
| 25 | Supplier export VAT | Xuất NCC có VAT |
| 26 | Other I/E | Xuất nhập khác |
| 27 | Installment collection | Thu tiền trả góp |
| 28 | Import VAT | Nhập có VAT |
| 29 | Export VAT | Xuất có VAT |
| 30 | Payment receipt confirmation | Xác nhận phiếu thu |
| 31 | Shipping payment confirmation | Xác nhận thanh toán vận chuyển |
| 32 | Gift import voucher | Phiếu nhập quà tặng |
| 33 | Gift export voucher | Phiếu xuất quà tặng |

### Accounting Account Type (`type`) — Loại tài khoản kế toán

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Bank account | Tài khoản ngân hàng |
| 3 | Store cash | Tiền mặt cửa hàng |
| 7 | Card swipe | Quẹt thẻ |

### Accounting Account Status (`status`) — Trạng thái tài khoản

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Active | Hoạt động |
| 2 | Inactive | Ngừng hoạt động |

---

## Customer (Khách hàng)

### Customer Type (`type`) — Loại khách hàng

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Retail | Khách lẻ |
| 2 | Wholesale | Khách buôn |
| 3 | Agent | Đại lý |

### Customer Gender (`gender`) — Giới tính

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Male | Nam |
| 2 | Female | Nữ |
| 3 | Unknown (retail bill only) | Không xác định |

---

## E-Commerce (Thương mại điện tử)

### E-commerce Platform appId — Sàn TMĐT

| Value | Platform | Tiếng Việt |
|---|---|---|
| 8142 | Lazada | Lazada |
| 8195 | Shopee | Shopee |
| 8237 | Sendo | Sendo |
| 8238 | Tiki | Tiki |
| 8855 | Tiktok Shop | Tiktok Shop |

### E-commerce Return Status (`nhanhStatus`) — Trạng thái hoàn hàng sàn TMĐT

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Refunded | Đã hoàn tiền |
| 2 | Processing | Đang xử lý |
| 3 | Request cancelled | Yêu cầu đã hủy |
| 4 | Under dispute | Đang tranh chấp |
| 5 | Refunding in progress | Đang hoàn tiền |

### E-commerce Return Type (`returnType`) — Loại hoàn hàng

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Instant refund | Hoàn tiền ngay |
| 2 | Return and refund | Trả hàng hoàn tiền |
| 3 | Exchange | Đổi hàng |

---

## Conversation (Hội thoại — Vpage)

### Conversation Type (`type`) — Loại hội thoại

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Comments | Bình luận |
| 2 | Messages | Tin nhắn |

### Conversation Status (`status`) — Trạng thái hội thoại

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Unread | Chưa đọc |
| 2 | Read | Đã đọc |

---

## Supplier (Nhà cung cấp)

### Supplier Type (`typeId`) — Loại nhà cung cấp

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Individual | Cá nhân |
| 2 | Business | Doanh nghiệp |

---

## Shipping (Vận chuyển)

### Shipping Connection Type (`sendCarrierType` / `type` in fee API) — Loại kết nối vận chuyển

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Nhanh.vn built-in connection (shared pricing) | Dùng bảng giá của Nhanh |
| 2 | Shop's own carrier account | Dùng tài khoản riêng của shop |

### Address Version (`locationVersion`) — Phiên bản địa chỉ

| Value | Description | Tiếng Việt |
|---|---|---|
| v1 | 3-level: City → District → Ward | 3 cấp: Tỉnh/TP → Quận/Huyện → Phường/Xã |
| v2 | 2-level: City → Ward | 2 cấp: Tỉnh/TP → Phường/Xã |

### Carrier Allow Test (`allowTest`) — Cho phép thử

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | View allowed, no try-on | Cho phép xem, không thử |
| 2 | Try-on allowed | Cho phép thử |
| 3 | No viewing | Không xem |
| 4 | View allowed, no ship fee collection | Cho phép xem, không thu phí ship |

---

## Promotion (Khuyến mại / Giảm giá)

### Coupon Value Type (`valueType`) — Loại giá trị coupon

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Cash amount | Tiền mặt |
| 2 | Percentage | Phần trăm |

### Coupon Status (`status`) — Trạng thái coupon

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Active | Hoạt động |
| 2 | Inactive | Ngừng hoạt động |

---

## Discount Type (`discountType`) — Loại giảm giá

| Value | Description | Tiếng Việt |
|---|---|---|
| cash | Fixed amount | Tiền mặt |
| percent | Percentage | Phần trăm |

---

## Department Status — Trạng thái phòng ban

| Value | Description | Tiếng Việt |
|---|---|---|
| 1 | Active | Hoạt động |
| 2 | Inactive | Ngừng hoạt động |

---

## Branch Price (Giá theo chi nhánh)

Products can have branch-specific pricing returned in `branchPrices` array:
```
[{branch: {id, name}, price, wholesalePrice}]
```
Sản phẩm có thể có giá theo chi nhánh trong mảng `branchPrices`.
