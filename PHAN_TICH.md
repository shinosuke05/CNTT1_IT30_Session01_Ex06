# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên
Phép chia batch / 2 trong Python cho kiểu số thực (float).Để nửa lớn hơn nhận thêm 1 đơn khi số đơn lẻ (chia đôi làm tròn lên) mà chỉ dùng số nguyên, ta dùng biểu thức:
(batch + 1) // 2
Kiểm tra với 625 đơn: (625 + 1) // 2 = 626 // 2 = 313 (nửa còn lại là 625 - 313 = 312, đúng với ví dụ 313 và 312, không mất đơn).
## 2. Chạy tay 1.000 đơn, sức chứa 500

| Lượt | batch trước | Điều kiện batch >= capacity | batch sau |
|---|---|---|---|
| 1 | 1000 | True (1000 >= 500) | 500 |
| 2 | 500 | True (500 >= 500) | 250 |
| 3 | 250 | False (250 >= 500) | dừng (250) |

Cách sửa điều kiện: Đổi thành while batch > capacity:

## 3. Vì sao capacity = 0 làm vòng lặp không dừng

| Lượt | batch |
|---|---|
| 0 (đầu) | 100 |
| 1 | 50.0 |
| 2 | 25.0 |
| 3 | 12.5 |

Kiểm tra cần thêm trước vòng lặp: if capacity <= 0 or n_orders < 0: return None

## 4. Số lần chia đôi theo n

| n | Số lần chia |
|---|---|
| 1.000 | 1 |
| 10.000 | 5 |
| 100.000 | 8 |
| 1.000.000 | 11 |

## 5. Vì sao là O(log n)
Mỗi lần chia đôi làm kích thước lô giảm mạnh (khoảng một nửa) nên số bước tăng theo logarit của n, tức O(log n) chứ không phải O(n). Không cần ghi cơ số của log vì các cơ số chỉ khác nhau một hệ số hằng số, mà ký hiệu Big-O bỏ qua hằng số nhân
## 6. Ước lượng với 8.000.000 đơn
8.000.000 gấp 1.000.000 (11 lần chia) 8 lần , nên ước lượng tăng thêm khoảng 3 lần -> khoảng 14 lần chia 