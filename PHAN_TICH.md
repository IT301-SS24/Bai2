# Phân tích và thiết kế: nhập lô mã đơn Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các mã đã nhập | Không nhập thêm (dùng list `stock` gồm `n` mã hiện có) | Từng dòng `<stt>. <mã>` (tính từ 1), cuối cùng `Có <n> mã` | Giữ đúng thứ tự nhập |
| 2. Kiểm tra lô | Chuỗi các mã cách nhau bởi dấu phẩy (đã chuẩn hóa bằng `normalize`) | `Lô <n> mã: không có mã lặp` hoặc `Lô <n> mã: mã thứ <j> lặp lại mã thứ <i> (<mã>)` | Khác hoa/thường (`ah000201` = `AH000201`); báo **lần lặp gặp đầu tiên**; lô rỗng: `Lỗi: Lô không có mã nào`; mã sai: `Lỗi: Mã đơn không hợp lệ: <chuỗi>` |
| 3. Nhập lô | Chuỗi các mã cách nhau bởi dấu phẩy | `Đã nhập <a> mã, bỏ <b> mã trùng`; nếu `b > 0` in thêm `Mã bị bỏ: <các mã cách nhau bởi ", ">` | Mã lặp trong chính lô chỉ nhập 1 lần; mã đã có từ trước bị bỏ theo đúng thứ tự gặp; nếu lô rỗng hoặc có 1 mã sai thì báo lỗi và **không nhập mã nào** |
| 4. Tra một mã | Chuỗi một mã đơn | `Mã <mã> ở vị trí <i>` hoặc `Chưa có mã <mã>` | Chuẩn hóa trước khi tra; mã sai: `Lỗi: Mã đơn không hợp lệ: <chuỗi>`; tra bằng từ điển `positions`, không duyệt list |
| 5. Thoát | Chọn `5` | `Hệ thống có <n> mã. Tạm biệt!` và dừng chương trình | Lựa chọn ngoài `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
1. Khởi tạo:
   - stock = make_stock()
   - known = set(stock)
   - positions = {code: pos for pos, code in enumerate(stock, 1)}
2. Lặp vô hạn:
   a. Gọi show_menu() để in menu 1-5.
   b. Đọc choice = input("Chọn chức năng (1-5): ").strip().
   c. Nếu choice == "1":
        In từng dòng "<pos>. <code>" từ stock, cuối cùng "Có <len(stock)> mã".
   d. Nếu choice == "2":
        Đọc chuỗi lô, tách & chuẩn hóa bằng parse_batch (lỗi -> in "Lỗi: <thông báo>").
        Gọi first_duplicate(codes) và in kết quả không lặp / lần lặp đầu tiên.
   e. Nếu choice == "3":
        Đọc chuỗi lô, tách & chuẩn hóa toàn bộ bằng parse_batch trước (lỗi -> in "Lỗi: ..." và không nhập mã nào).
        Ghi lại old_len = len(stock), gọi import_batch(stock, known, codes).
        Cập nhật positions cho các mã mới từ chỉ số old_len đến len(stock) - 1.
        In số mã đã nhập, số mã bỏ trùng, và danh sách mã bị bỏ (nếu có).
   f. Nếu choice == "4":
        Đọc mã đơn, chuẩn hóa và tra vị trí bằng position_of(positions, raw_code) (lỗi -> in "Lỗi: ...").
        In vị trí hoặc "Chưa có mã <mã>".
   g. Nếu choice == "5":
        In "Hệ thống có <len(stock)> mã. Tạm biệt!" rồi thoát vòng lặp.
   h. Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.".
```

## 3. Các bước, lưu đồ của first_duplicate; chạy tay

### Các bước thuật toán (`first_duplicate(codes)`)

- **B1**: Khởi tạo từ điển rỗng `seen = {}` (ánh xạ `mã đơn -> vị trí xuất hiện đầu tiên`, tính từ 1).
- **B2**: Duyệt từng phần tử `(pos, code)` trong `codes` từ trái sang phải (`pos` bắt đầu từ `1`):
  - Kiểm tra `code in seen` (tra bảng băm trung bình $O(1)$).
  - Nếu có: trả về ngay cặp `(seen[code], pos)` — đây chính là lần lặp gặp đầu tiên.
  - Nếu chưa: ghi `seen[code] = pos`.
- **B3**: Nếu duyệt hết mà không gặp mã lặp, trả về `None`.

### Lưu đồ

```mermaid
flowchart TD
    A["Bắt đầu: nhận codes"] --> B["seen = {}<br/>pos = 1"]
    B --> C{"pos <= len(codes)?"}
    C -- "Sai" --> D["Trả về None"]
    C -- "Đúng" --> E["code = codes[pos - 1]"]
    E --> F{"code in seen?"}
    F -- "Đúng" --> G["Trả về (seen[code], pos)"]
    F -- "Sai" --> H["seen[code] = pos<br/>pos += 1"]
    H --> C
```

### Bảng chạy tay với lô `201, 202, 203, 202, 201`

(Viết tắt cho `AH000201, AH000202, AH000203, AH000202, AH000201`.)

| Mã thứ | Mã | Đã gặp chưa? | Từ điển sau bước |
|---|---|---|---|
| 1 | `AH000201` | Chưa | `{"AH000201": 1}` |
| 2 | `AH000202` | Chưa | `{"AH000201": 1, "AH000202": 2}` |
| 3 | `AH000203` | Chưa | `{"AH000201": 1, "AH000202": 2, "AH000203": 3}` |
| 4 | `AH000202` | Rồi (ở vị trí `2`) | Dừng, trả về `(2, 4)` |

Mã thứ `5` (`AH000201`) không cần xét nữa vì lần lặp gặp đầu tiên là mã thứ `4` lặp lại mã thứ `2`.

## 4. Ba cấu trúc dữ liệu song song

| Cấu trúc | Kiểu | Trả lời câu hỏi nào? | Cập nhật khi nào? |
|---|---|---|---|
| `stock` | `list` | Hệ thống có những mã nào theo đúng thứ tự nhập? (Chức năng 1, tổng số mã) | Khởi tạo từ `make_stock()`; thêm vào cuối khi nhập lô (chức năng 3) |
| `known` | `set` | Mã này đã có trong hệ thống chưa? (Kiểm tra trùng khi nhập lô nhanh $O(1)$) | Khởi tạo bằng `set(stock)`; thêm mã mới đồng thời với `stock` trong `import_batch` |
| `positions` | `dict` | Mã này nằm ở vị trí thứ mấy (tính từ 1)? (Chức năng 4, tra $O(1)$ không duyệt list) | Khởi tạo từ `enumerate(stock, 1)`; cập nhật cho các mã mới thêm sau mỗi lần gọi `import_batch` |

Giữ song song 3 cấu trúc giúp mỗi chức năng đạt tốc độ tối ưu mà vẫn bảo toàn thứ tự nhập của người dùng.

## 5. Số phép so và Big-O

Với lô `n = 200.000` mã **không lặp**:

- **Số phép so của bản cũ** (so từng mã với mọi mã đứng trước):
  $$\frac{n(n - 1)}{2} = \frac{200.000 \times 199.999}{2} = 19.999.900.000 \text{ phép so } (\approx 2 \times 10^{10})$$

| Thao tác | Bản cũ (duyệt `list`) | Bản mới (bảng băm `set`/`dict`) |
|---|---|---|
| Kiểm tra lô (`first_duplicate`, `n` mã) | $O(n^2)$ | $O(n)$ trung bình |
| Nhập lô (`import_batch`, lô `m` mã vào hệ thống `s` mã) | $O(m \cdot (s + m))$ | $O(m)$ trung bình |
| Tra một mã (`position_of`, hệ thống `s` mã) | $O(s)$ | $O(1)$ trung bình |

Nhờ tra bảng băm `O(1)` thay vì duyệt tuyến tính, bản mới xử lý lô 200.000 mã trong chưa đến 1 giây.
