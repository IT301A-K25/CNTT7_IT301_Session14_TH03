# Phân tích và thiết kế: đơn thuốc An Khang

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Tạo đơn | `phone_text` (str: 10 chữ số, bắt đầu bằng `0`, bỏ khoảng trắng); `items_text` (str: các dòng `MÃ xSỐ LƯỢNG` cách nhau dấu phẩy, mã 2-8 ký tự chữ/số, số lượng 1-10) | `Đã tạo đơn DTxxxx.` | - SĐT sai: `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`<br>- Dòng thuốc sai dạng (thiếu `x`, số lượng `0`/`11`, mã quá ngắn, ký tự lạ, rỗng): `Lỗi: Dòng thuốc sai dạng: <phần sai>`<br>- Thuốc lặp (kể cả khác hoa/thường): `Lỗi: Thuốc lặp trong đơn: <MÃ>` |
| 2. Tra cứu theo khách | `phone_text` (str); `sub_choice` (`"1"` hoặc `"2"`) | - Chọn `1`: `Các đơn: DT0001, DT0003`<br>- Chọn `2`: `Mua nhiều nhất: VITC (4)` | - SĐT sai: `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`<br>- Khách chưa có đơn (hoặc đã hủy hết): `Lỗi: Khách <số> chưa có đơn`<br>- Chọn khác `1`/`2`: `Lựa chọn không hợp lệ.` |
| 3. Hủy đơn | `order_text` (str: mã đơn `DTxxxx`, không phân biệt hoa/thường) | `Đã hủy đơn của khách <số>.` | - Không tồn tại hoặc đã hủy trước đó: `Lỗi: Không có đơn <MÃ>` |
| 4. Thoát | `choice` = `"4"` | `Đang lưu <N> đơn. Tạm biệt!` | - Chọn ngoài `1`-`4`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo sổ đơn mẫu `book = make_book()` gồm `orders`, `by_phone`, `next` (có sẵn `DT0001`..`DT0003`).
2. Lặp vô hạn:
   - In menu chính (`show_menu()`), đọc lựa chọn `choice`.
   - Nếu `choice == "1"`: đọc SĐT và chuỗi thuốc, gọi `add_order(book, phone, items)` trong `try/except ValueError`.
   - Nếu `choice == "2"`: đọc SĐT và lựa chọn phụ (`1` hoặc `2`), gọi `orders_of` hoặc `top_medicine` trong `try/except ValueError`.
   - Nếu `choice == "3"`: đọc mã đơn, gọi `cancel_order(book, order_id)` trong `try/except ValueError`.
   - Nếu `choice == "4"`: in tổng số đơn hiện có và thoát vòng lặp.
   - Ngược lại: thông báo lựa chọn không hợp lệ và tiếp tục vòng lặp.

## 3. Hai dict sau từng thao tác

| Thao tác | `orders` | `by_phone` |
|---|---|---|
| Khởi tạo `make_book()` | `{"DT0001": ("0912345678", [("PARA", 2), ("VITC", 1)]), "DT0002": ("0987654321", [("AMOX", 1)]), "DT0003": ("0912345678", [("VITC", 3)])}` | `{"0912345678": ["DT0001", "DT0003"], "0987654321": ["DT0002"]}` |
| Tra cứu `0912345678` (chọn 1) | Không đổi | Không đổi |
| Tra cứu `0912345678` (chọn 2) | Không đổi | Không đổi |
| Tạo đơn lỗi `PARA x1, VITC x2, para x3` | Không đổi (`next` vẫn là `4`) | Không đổi |
| Tạo đơn lỗi `AMOX 2` | Không đổi (`next` vẫn là `4`) | Không đổi |

## 4. Thời điểm tạo mã đơn; Big-O tra theo khách

- **Vì sao tạo mã đơn sau khi đã kiểm tra xong dữ liệu**: Nếu tăng `book["next"]` trước khi kiểm tra SĐT và danh sách thuốc, khi đơn bị lỗi và ném `ValueError`, mã đơn sẽ bị nhảy cóc (ví dụ từ `DT0003` nhảy lên `DT0005`), vi phạm tính liên tục của mã đơn. Kiểm tra hợp lệ toàn bộ trước giúp đảm bảo chỉ đơn thành công mới được cấp mã.
- **Big-O tra đơn theo khách**:
  - Dùng `by_phone` (dict ánh xạ SĐT -> list mã đơn): tra cứu `orders_of` chỉ tốn **$O(1)$** trung bình để lấy danh sách mã đơn của khách (không phụ thuộc tổng số đơn $N$ của toàn chuỗi nhà thuốc).
  - Duyệt `list` toàn bộ đơn: mỗi lần tra phải kiểm tra toàn bộ $N$ đơn, tốn **$O(N)$**, rất chậm khi hệ thống có hàng chục nghìn đơn.
