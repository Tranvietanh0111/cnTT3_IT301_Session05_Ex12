# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1\. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
| --- | --- | --- | --- |
| `remove_cancelled` | orders: list các tuple (str, str) | số đơn đã xóa |   |
| Không có đơn hủy hoặc list rỗng |   |   |   |

số đơn ban đầu, list rỗng

|  
| `keep_last` | orders: list; k: number | số đơn đã bỏ | k >= len: 0, giữ nguyên. k \<= 0: trả len, list rỗng. |  
| `cleanup_message` | orders: list các tuple; k: int | Đã xóa ...đơn hủy, bỏ .. đơn cũ, còn .,.đơn | Theo hai hàm trên; list rỗng |

## 2\. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch

for o in orders:  
    if is\_cancelled(o\[1\]):  
        orders.remove(o)

Sau khi xóa GF2, GF3 lùi về chỉ số 1, nhưng vòng lặp đã sang chỉ số 2 nên GF3 bị bỏ sót. Tổng số tham chiếu dịch: 6.

## 3\. Cách dọn một lượt; chạy tay ví dụ

read: duyệt từng đơn đúng một lần.

write: vị trí ghi đơn được giữ tiếp theo (bắt đầu từ 0).

Đơn không hủy: orders\[write\] = orders\[read\], tăng write. Đơn hủy: bỏ qua.

Cuối cùng: del orders\[write:\] để cắt phần thừa; số đơn xóa = len - write.

| Bước | Chỉ số đọc | Chỉ số ghi | List |
| --- | --- | --- | --- |
| 1 | 0 (GF1, giữ) | 1 | 1 2 3 4 5 6 7 |
| 2 | 1 (GF2, hủy) | 1 | 1 2 3 4 5 6 7 |
| 3 | 2 (GF3, hủy) | 1 | 1 2 3 4 5 6 7 |
| 4 | 3 (GF4, giữ) | 2 | 1 4 3 4 5 6 7 |
| 5 | 4 (GF5, giữ) | 3 | 1 4 5 4 5 6 7 |
| 6 | 5 (GF6, hủy) | 3 | 1 4 5 4 5 6 7 |
| 7 | 6 (GF7, giữ) | 4 | 1 4 5 7 5 6 7 |

## 4\. keep\_last có ghi đè không

Không. Đặt d = len - k > 0, ta gán orders\[i\] = orders\[d + i\] với i tăng dần. Ô nguồn d + i luôn đứng sau ô đích i.

Các ô đã bị ghi là 0..i-1, đều nhỏ hơn d + i, nên đơn chưa dời không bị mất

## 5\. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
| --- | --- | --- |
| Bẫy 1: `remove_cancelled(L)` | 2; còn A, D | 2; còn A, D |
| Bẫy 2: `remove_cancelled([("A","DONE")])` | 0; giữ nguyên | 0; giữ nguyên |
| Bẫy 2: toàn hủy (2 đơn) | 2; `[]` | 2; `[]` |
| Bẫy 3: `keep_last([1,2,3], 5)` | 0; `[1,2,3]` | 0; `[1,2,3]` |
| Bẫy 3: `keep_last([1,2,3], 0)` | 3; `[]` | 3; `[]` |
| Bẫy 3: `keep_last([1,2,3], -4)` | 3; `[]` | 3; `[]` |
| Bẫy 4: `same = L`, dọn rồi giữ 1 | `same is L` là True; còn D | True; còn D |
| Bẫy 5: 200.000 đơn, `k = 1000` | xóa 66667, bỏ 132333, còn 1000, dưới 1 giây | đúng như mong đợi, đạt test 1 giây |

## 6\. Độ phức tạp

| Cách | Thời gian | Bộ nhớ phụ |
| --- | --- | --- |
| Bản cũ |   
O(n²) | O(1) |
| remove\_cancelled | O(n) | O(1) |
| keep\_last | O(n) | O(1) |