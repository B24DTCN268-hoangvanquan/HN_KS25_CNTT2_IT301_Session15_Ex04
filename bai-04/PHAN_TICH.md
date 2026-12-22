# Phân tích lỗi: báo cáo số phép so sánh

## 1. Mỗi dòng dem += 1 đang đếm gì

| Hàm | Vị trí bộ đếm | Thực ra đếm |
|---|---|---|
| `selection_sort_dem` | Ngoài vòng `j`, ngay trước swap | Số lượt ngoài (`n - 1`, luôn là 4 với `n = 5`) |
| `bubble_sort_dem` | Bên trong `if a[j] > a[j + 1]` | Số lần đổi chỗ (swap), bỏ qua các lần so không đổi chỗ |
| `insertion_sort_dem` | Bên trong `while j >= 0 and a[j] > key` | Số lần dịch phần tử sang phải, bỏ qua lần so làm vòng dừng |

## 2. Selection trên list đã xếp

- Với `n = 5`, vòng trong chạy lần lượt `4, 3, 2, 1` lần.
- Tổng số phép so sánh thật: `4 + 3 + 2 + 1 = 10` (công thức `n * (n - 1) // 2`).

## 3. Bubble trên list gần xếp xong

- Đầu vào `[12, 25, 18, 31, 40]`:
  - Lượt `i = 0`: so `(12, 25)` (không đổi), `(25, 18)` (đổi -> `[12, 18, 25, 31, 40]`), `(25, 31)` (không đổi), `(31, 40)` (không đổi) -> 4 lần so, 1 lần đổi.
  - Lượt `i = 1`: so `(12, 18)`, `(18, 25)`, `(25, 31)` (không đổi) -> 3 lần so, `swapped = False` nên dừng sớm.
- Tổng số phép so sánh thật: `7`; mã cũ báo `1`.

## 4. Insertion trên list gần xếp xong

- Đầu vào `[12, 25, 18, 31, 40]`:
  - `i = 1` (`key = 25`): so `25 > 12` -> dừng ở `else: break` (1 lần so).
  - `i = 2` (`key = 18`): so `25 > 18` (dịch), so `12 > 18` -> dừng (2 lần so).
  - `i = 3` (`key = 31`): so `25 > 31` -> dừng (1 lần so).
  - `i = 4` (`key = 40`): so `31 > 40` -> dừng (1 lần so).
- Tổng số phép so sánh thật: `5` (cả lần so làm vòng dừng đều được đếm); mã cũ báo `1`.

## 5. Vì sao dòng xếp ngược trùng số đúng

- Khi mảng xếp ngược hoàn toàn, mọi lần so cặp dữ liệu đều dẫn tới đổi chỗ / dịch chuyển, nên số lần swap/shift ngẫu nhiên bằng đúng `n * (n - 1) // 2 = 10`.

## 6. Bảng sau khi sửa và thuật toán nên dùng

| Dữ liệu | Selection | Bubble | Insertion | Khuyến nghị |
|---|---|---|---|---|
| đã xếp | 10 | 4 | 4 | Insertion / Bubble (cờ dừng sớm) |
| gần xếp xong | 10 | 7 | 5 | Insertion |
| xáo trộn | 10 | 9 | 8 | Insertion (cho danh sách nhỏ) |
| xếp ngược | 10 | 10 | 10 | Không nên dùng $O(n^2)$ cho mảng lớn; với mảng nhỏ cả 3 đều $O(n^2)$ |

## 7. Đếm thêm j >= 0

- Nếu đếm thêm `j >= 0`, tổng số đếm tăng thêm một lượng tuyến tính/bậc hai nhỏ (tối đa `O(n^2)` ở trường hợp xấu).
- Kết luận "gấp đôi `n` thì số đếm gấp khoảng 4 lần" ở trường hợp xấu/trung bình **không đổi**, vì bậc độ lớn vẫn là $O(n^2)$.

## 8. Bộ dữ liệu thử

| Dữ liệu | Selection | Bubble | Insertion |
|---|---|---|---|
| List rỗng `[]` | 0 | 0 | 0 |
| Một phần tử `[7]` | 0 | 0 | 0 |
| 100 phần tử đã xếp | 4950 | 99 | 99 |
| 100 phần tử xếp ngược | 4950 | 4950 | 4950 |
