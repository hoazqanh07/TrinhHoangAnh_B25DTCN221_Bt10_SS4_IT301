# Phân tích và thiết kế: định dạng số tiền trên biên lai

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `format_money` | `amount` (`int`) | `str`: chuỗi có dấu chấm ngăn cách mỗi 3 chữ số từ phải sang | - Dưới 1000: giữ nguyên (`0` -> `"0"`)<br>- Thiếu 0 đầu nhóm: bù đủ 3 chữ số (`1005` -> `"1.005"`)<br>- Số âm: dấu `-` ở đầu (`-1500000` -> `"-1.500.000"`)<br>- Số lớn: giữ nguyên (`2500000000` -> `"2.500.000.000"`) |
| `receipt_line` | `name` (`str`), `amount` (`int`) | `str`: `"Chuyển tiền cho <tên>: <số tiền>đ"` đã xóa khoảng trắng thừa | - `name` trống hoặc toàn dấu cách: thay bằng `"Không rõ người nhận"` |

## 2. Ba câu hỏi kiểm tra cho format_money

- Cơ sở: `0 <= amount < 1000`, trả về `str(amount)`.
- Phần ghép: Nối `format_money(amount // 1000)` + `"."` + 3 chữ số cuối `amount % 1000` (đã thêm `0` ở đầu nếu nhỏ hơn 100).
- Tiến về cơ sở: Mỗi lần gọi truyền `amount // 1000` làm mất 3 chữ số cuối nên số nhỏ dần và chạm mốc dưới 1000.

## 3. Chạy tay format_money(1005000)

| Lời gọi | amount | Phần đầu | Ba chữ số cuối | Trả về |
|---|---|---|---|---|
| 1 | 1005000 | `format_money(1005)` | `"000"` | `"1.005.000"` |
| 2 | 1005 | `format_money(1)` | `"005"` | `"1.005"` |
| 3 | 1 | Không có | Không có | `"1"` |

Bước làm cách viết nhanh ra 1.5.0: Nối trực tiếp `str(amount % 1000)` mà không đệm số `0` ở đầu nên `5` thành `"5"` và `0` thành `"0"`.

## 4. Xử lý số âm ở đâu

Xử lý trước khi đệ quy (`if amount < 0: return "-" + format_money(-amount)`). Nếu để ở cơ sở (`amount < 1000`), mọi số âm sẽ dừng ngay mà không chia nhóm; còn để ở phần ghép thì dấu `-` bị lặp ở các tầng hoặc đứng sai chỗ (`-.999`).

## 5. Số lời gọi với số có d chữ số

Cần làm tròn lên của d/3 lời gọi. Không lo `RecursionError` vì giới hạn của Python là 1000 tầng (khoảng 3000 chữ số), vượt xa số tiền thực tế.

Nếu dùng `str(amount)` rồi chèn dấu chấm từ phải sang thì không cần đệ quy:
- Ưu điểm: Không tốn call stack và không mất số `0` đầu nhóm (`005`).
- Nhược điểm: Phải tách dấu `-` riêng để tránh lỗi `-.999` và tạo nhiều chuỗi trung gian khi cắt nối.

## 6. Độ phức tạp

- Theo số chữ số d: O(d) vì số tầng đệ quy là d/3, mỗi tầng làm phép chia và nối chuỗi trong O(1).
- Theo giá trị n: O(log n) vì mỗi bước chia n cho 1000 nên mất log cơ số 1000 của n bước.
- Cả hai đều đúng vì: số chữ số d bằng phần nguyên của log cơ số 10 của n cộng 1, chỉ khác nhau hằng số nhân nên tương đương nhau trong Big-O.