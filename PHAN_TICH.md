# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về / báo lỗi trong các bẫy |
|---|---|---|---|
| `discounted_price(price, percent)` | `price`, `percent`: số nguyên | Một giá sau giảm, làm tròn xuống nghìn và tối thiểu 1.000đ | `percent` ngoài 1..90: `ValueError` với thông báo trong đề |
| `apply_discount_in_place(prices, percent)` | `prices`: list số nguyên; `percent`: số nguyên | `None`; sửa trực tiếp list | Phần trăm sai: `ValueError` trước khi giá đầu tiên bị sửa; list rỗng vẫn chạy bình thường |
| `discounted_copy(prices, percent)` | `prices`: list số nguyên; `percent`: số nguyên | List mới cùng thứ tự; list gốc không đổi | Phần trăm sai: `ValueError`; list rỗng trả `[]` |
| `total_after_discount(prices, percent)` | `prices`: list số nguyên; `percent`: số nguyên | Tổng giá sau giảm (số nguyên) | Phần trăm sai: `ValueError`; list rỗng trả `0` |

## 2. Công thức làm tròn xuống đến nghìn đồng

`(price * (100 - percent) // 100_000) * 1_000`, sau đó lấy ít nhất `1_000`.

| Giá gốc | Giảm 15% | Sau làm tròn |
|---|---|---|
| 259.000 | 220.150 | 220.000 |
| 99.000 | 84.150 | 84.000 |
| 1.500 | 1.275 | 1.000 |

## 3. Hình các list trong bộ nhớ sau mỗi hàm

Giả sử ban đầu `prices = [259000, 99000]`.

**`apply_discount_in_place(prices, 15)` — 1 list, không tạo list mới**
```text
prices, alias ──> [220000, 84000]
```

**`discounted_copy(prices, 15)` — 2 list**
```text
prices ──> [259000, 99000]       result ──> [220000, 84000]
```

**`total_after_discount(prices, 15)` — 1 list**
```text
prices ──> [259000, 99000]       total = 304000
```

## 4. Độ phức tạp

Với `n` là số sản phẩm:

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | O(1) | O(1) |
| `apply_discount_in_place` | O(n) | O(1) |
| `discounted_copy` | O(n) | O(n), tạo list mới có n phần tử |
| `total_after_discount` | O(n) | O(1) |

`apply_discount_in_place` không dùng `discounted_copy` rồi gán đè vì bản sao cần thêm bộ nhớ cho n giá mới, còn áp dụng phải sửa list hiện tại và không tạo list.

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không

Với 200.000 sản phẩm, `discounted_copy` gọi `discounted_price` 200.000 lần nên kiểm tra `percent` 200.000 lần. Vẫn là O(n), không đổi Big-O. Nếu phần trăm sai, `apply_discount_in_place` lỗi ngay ở lần gọi đầu tiên: kiểm tra xảy ra trước khi hàm trả giá mới để gán vào list, nên list không bị giảm giá dở dang.

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không
