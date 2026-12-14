# Phân tích và thiết kế: hàng đợi thanh toán MoMo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng đợi | Không nhập | Mỗi yêu cầu một dòng, rồi `Đang chờ: 4 yêu cầu` | Hàng trống: `Đang chờ: 0 yêu cầu` |
| 2. Gửi yêu cầu | Số điện thoại, số tiền (chuỗi) | `Đã nhận YC00005: 300.000đ.` | `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`; `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 50.000.000` |
| 3. Xử lý yêu cầu | k (chuỗi) | `Đã xử lý YC00001: 150.000đ` cho từng yêu cầu, theo thứ tự gửi | k quá lớn: xử lý hết; k sai: `Lỗi: Số yêu cầu phải là số nguyên dương`; hàng trống: `Lỗi: Không có yêu cầu đang chờ` |
| 4. Đo | Không nhập | Bảng thời gian ba cách và byte của list, deque | Không có |
| 5. Thoát | Không nhập | `MoMo cảm ơn bạn!` | Không có |
| Menu | Lựa chọn (chuỗi) | Chạy chức năng rồi in lại menu | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Tạo hàng đợi mẫu bằng `make_queue()`.
2. Lặp: in menu, đọc lựa chọn, gọi hàm nghiệp vụ, in kết quả hoặc `Lỗi: ...`, quay về menu; chọn 5 thì thoát.

## 3. Thời gian

| Cách | Lấy một phần tử (Big-O) | Lấy hết n phần tử (Big-O) |
|---|---|---|
| list.pop(0) | O(n) | O(n²) |
| LinkedQueue | O(1) | O(n) |
| deque.popleft | O(1) | O(n) |

Phiên bản Python, máy đo: Python 3.12.3, Linux.

| n | list.pop(0) (ms) | LinkedQueue (ms) | deque (ms) |
|---|---|---|---|
| 20.000 | 29,5 | 2,0 | 0,6 |
| 40.000 | 119,8 (x4,1) | 3,9 (x2,0) | 0,9 (x1,5) |
| 80.000 | 480,8 (x4,0) | 11,5 (x2,9) | 2,0 (x2,2) |

Khi n gấp đôi, `list.pop(0)` tăng khoảng 4 lần, hai cách còn lại khoảng 2 lần (số nhỏ nên dao động).

## 4. Bộ nhớ

80.000 phần tử: list 640.056 byte, deque 660.760 byte (deque hơn khoảng 3%).

## 5. Kết luận

- LinkedQueue: O(1) nhưng chậm hơn deque, tốn bộ nhớ hơn (mỗi nút là một đối tượng), phải tự bảo trì.
- deque: nhanh nhất, có sẵn trong thư viện chuẩn, bộ nhớ chỉ nhỉnh hơn list.
- Kết luận: MoMo dùng `collections.deque`.