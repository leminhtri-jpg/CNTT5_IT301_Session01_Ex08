# Phân tích lỗi xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

Với `size = 3`, phép tính `7 // 3` cho kết quả `2`. Đây là số
trang đầy. Còn 1 đơn nên cần thêm trang thứ ba.

| Số đơn | n_orders // size | Số trang đúng |
|---:|---:|---:|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Với `size` là số nguyên dương, công thức làm tròn lên chỉ dùng
số nguyên là `(n_orders + size - 1) // size`. Công thức tính thêm
một trang khi còn đơn dư. Khi chia hết hoặc khi có 0 đơn, kết quả
vẫn đúng.

## 2. Vị trí bắt đầu của trang 1

Trong mã cũ, `newest_first[0]` là đơn mới nhất `DH8007`.
Tuy nhiên, với trang 1, lệnh `start = page * size` tính ra
`1 * 3 = 3`. Vì bắt đầu ở chỉ số 3, hàm bỏ qua ba đơn mới nhất
và lấy `DH8004` làm đơn đầu tiên.

Trên danh sách xếp từ mới đến cũ, công thức đúng là
`start = (page - 1) * size`. Trang 1 bỏ qua 0 đơn, trang 2 bỏ qua
3 đơn. Bản sửa áp dụng số đơn cần bỏ qua trực tiếp trên `orders`.

## 3. Vì sao trang 0 hiện đơn

Khi `page = 0`, mã cũ tính `start = 0 * 3 = 0`. Lát cắt
`newest_first[0:3]` lấy ba đơn mới nhất dù trang 0 không tồn tại.

Trước khi lấy đơn, hàm kiểm tra số trang hợp lệ. Nếu `page < 1`
hoặc `page > total_pages(len(orders), size)` thì trả về `[]`.
Danh sách rỗng có 0 trang nên yêu cầu trang 1 cũng trả về `[]`.

## 4. Bộ nhớ phụ của orders[::-1]

Với 50.000 đơn, `orders[::-1]` tạo một list mới có 50.000 vị trí
chứa tham chiếu đến các mã đơn. Sau đó, lát cắt lấy trang lại tạo
thêm một list kết quả. Vì bản sao đầu tiên luôn chứa đủ n đơn,
bộ nhớ phụ của hàm cũ là O(n), kể cả khi khách chỉ xem 3 đơn.

## 5. Vị trí đơn mới nhất của trang và chạy tay trang 2

Gọi `n = len(orders)`. Đơn mới nhất toàn danh sách có chỉ số `n - 1`.
Trước trang `page` có `(page - 1) * size` đơn mới hơn. Vì vậy,
chỉ số của đơn đầu tiên cần lấy là:

`i = n - 1 - (page - 1) * size`

Với 7 đơn, trang 2 và mỗi trang 3 đơn, chỉ số bắt đầu là
`7 - 1 - (2 - 1) * 3 = 3`.

| Lượt | i | Đơn thêm vào kết quả |
|---:|---:|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

Kết quả là `['DH8004', 'DH8003', 'DH8002']`. Sau mỗi lượt, hàm
giảm `i` đi 1. Hàm dừng khi đã lấy đủ `size` đơn hoặc khi `i < 0`.
Nhờ điều kiện thứ hai, trang 3 chỉ lấy `DH8001` ở chỉ số 0.

## 6. Bảng độ phức tạp

Gọi `n` là tổng số đơn và `k` là số đơn thực sự có trên trang.
Với trang hợp lệ, `1 <= k <= min(n, size)`. Bộ nhớ phụ dưới đây
tính cả list kết quả theo quy ước của đề.

| Phiên bản | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n), vì phải duyệt toàn bộ danh sách để tạo bản đảo | O(n), vì có bản sao đủ n đơn |
| Sau khi sửa, trang hợp lệ | O(k), vì chỉ đọc k đơn của trang | O(k), vì chỉ lưu k đơn kết quả |
| Sau khi sửa, trang không hợp lệ | O(1) | O(1) |

Khi trang có đủ `size` đơn, hàm mới dùng O(size) thời gian và
O(size) bộ nhớ tính cả kết quả. Ngoài list kết quả, hàm chỉ cần
một số biến cố định và giữ nguyên thứ tự của `orders`.