# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem quầy thuốc | Chọn `1` (str) | Mỗi thuốc: `<i>. <mã> | <tên> | <số hộp> hộp`, cuối cùng: `Đang lưu <size>/<capacity> ô, đã chép <copies> lần` | Bẫy 1 (ô trống `None`): `items()` chỉ lấy `size` phần tử đầu, không in ô trống |
| 2. Nhập thuốc | `mã` (str), `tên` (str), `số hộp` (str) | Mã mới: `Đã thêm mới <MÃ>: còn <n> hộp.`<br>Mã đã có: `Đã cộng thêm <MÃ>: còn <n> hộp.` | Mã sai dạng: `Lỗi: Mã thuốc phải có dạng LC và 3 chữ số`<br>Số hộp <= 0 hoặc không phải số: `Lỗi: Số hộp phải là số nguyên dương`<br>Tên rỗng với mã mới: `Lỗi: Tên thuốc không được để trống` |
| 3. Tra cứu thuốc | `mã` (str) | Có thuốc: `Vị trí <i>: <tên>, còn <n> hộp (so sánh <k> mã).` | Không có: `Không có thuốc này (so sánh <k> mã).` |
| 4. Bán thuốc | `mã` (str), `số hộp` (str) | `Đã bán <MÃ>: còn <n> hộp.` | Không có mã: `Lỗi: Không có thuốc <MÃ>`<br>Số hộp sai: `Lỗi: Số hộp phải là số nguyên dương`<br>Bán quá tồn: `Lỗi: Không đủ hàng: còn <n> hộp` |
| 5. Thoát / Menu sai | Chọn `5` hoặc ký tự khác (str) | Chọn `5`: `Đã đóng quầy. Chúc sức khỏe!` và dừng vòng lặp | Menu sai (Bẫy 4): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo quầy bằng `make_shelf()` (có sẵn 3 thuốc mẫu `LC101`, `LC102`, `LC103`, `size = 3`, `capacity = 4`, `copies = 0`).
2. Vào vòng lặp `while True`: in menu bằng `show_menu()` và đọc lựa chọn của người dùng.
3. Rẽ nhánh theo lựa chọn:
   - `1`: gọi `show_shelf(shelf)` để in danh sách từ `shelf.items()` và thống kê ô nhớ.
   - `2`: đọc `mã`, `tên`, `số hộp`, gọi `receive(shelf, code, name, qty_text)` trong khối `try/except ValueError`.
   - `3`: đọc `mã`, đặt lại `shelf.checks = 0`, gọi `shelf.find(code)` và in vị trí (1-based) hoặc báo không có cùng số lần so sánh.
   - `4`: đọc `mã`, `số hộp`, gọi `sell(shelf, code, qty_text)` trong khối `try/except ValueError`.
   - `5`: in câu chào tạm biệt rồi `break` để thoát.
   - Khác `1`–`5`: in thông báo lựa chọn không hợp lệ và lặp lại.
4. Mọi lỗi dữ liệu ở chức năng 2 và 4 đều bắt `ValueError`, in `Lỗi: <thông báo>`, giữ nguyên quầy và quay lại menu.

## 3. Mảng động khi thêm 1 đến 9 thuốc

| Lần thêm | size | capacity | copies |
|---|---|---|---|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 2 | 1 |
| 3 | 3 | 4 | 3 |
| 4 | 4 | 4 | 3 |
| 5 | 5 | 8 | 7 |
| 6 | 6 | 8 | 7 |
| 7 | 7 | 8 | 7 |
| 8 | 8 | 8 | 7 |
| 9 | 9 | 16 | 15 |

Tổng số lần chép khi thêm $n$ thuốc: khi gấp đôi ở các mốc $1, 2, 4, 8, \dots$, tổng số phần tử phải chép là $1 + 2 + 4 + \dots + 2^k < 2n$ (tức khoảng dưới $2n$ lần chép). Vì tổng số lần chép tỉ lệ tuyến tính với $n$ nên chia đều cho $n$ lần thêm, trung bình mỗi lần `append` chỉ chép ít hơn 2 phần tử — do đó thêm vào cuối vẫn rất nhanh (trung bình $O(1)$).

## 4. Tìm theo mã và Big-O

- Số lần so sánh của `find` (với quầy có $n$ thuốc):
  - Mã ở đầu quầy: **1** lần.
  - Mã ở cuối quầy: **$n$** lần.
  - Mã không có trong quầy: **$n$** lần.

| Thao tác | Big-O | Lý do |
|---|---|---|
| `append` (không đổi vùng) | $O(1)$ | Ghi thẳng vào `_data[size]` và tăng `size` lên 1 |
| `append` (khi đổi vùng) | $O(n)$ (trung bình $O(1)$) | Phải tạo mảng gấp đôi và chép $n$ phần tử sang, nhưng chỉ xảy ra sau mỗi lũy thừa của 2 |
| `find` | $O(n)$ | Duyệt tuần tự từ đầu đến khi gặp mã hoặc hết $n$ phần tử |
| `items` | $O(n)$ | Duyệt và trả về danh sách gồm đúng `size` phần tử đầu |
