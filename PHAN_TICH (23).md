# Phân tích lỗi bộ đếm phép so sánh

## 1. Dòng `dem += 1` đang đếm gì

| Hàm | Vị trí `dem += 1` (mã cũ) | Đang đếm | Phải đếm |
|---|---|---|---|
| `selection_sort_dem` | Sau vòng trong, một lần mỗi lượt `i` | Số lượt `i` (n − 1) | Mỗi lần chạy `a[j] < a[min_index]` |
| `bubble_sort_dem` | Trong khối `if`, trước khi đổi chỗ | Số lần đổi chỗ | Mỗi lần chạy `a[j] > a[j + 1]` |
| `insertion_sort_dem` | Trong thân `while`, trước khi dịch | Số lần dịch | Mỗi lần chạy `a[j] > key` |

## 2. Selection trên list đã xếp `[12, 18, 25, 31, 40]`

Ở lượt `i`, vòng trong chạy từ `j = i + 1` đến `n − 1`, tức `n − 1 − i` lần:

- i = 0: 4 lần
- i = 1: 3 lần
- i = 2: 2 lần
- i = 3: 1 lần

Tổng thật: 4 + 3 + 2 + 1 = 10 = n(n − 1)/2.

Mã cũ in 4 vì `dem += 1` chỉ chạy một lần mỗi lượt, bỏ qua mọi phép so trong vòng trong. Selection không dừng sớm nên luôn cho 10 với mọi đầu vào.

## 3. Bubble trên `[12, 25, 18, 31, 40]` (có cờ)

Lượt 0 (so 4 cặp):

| Cặp | So sánh | Đổi chỗ? | Mảng sau lần so |
|---|---|---|---|
| (12, 25) | 12 > 25? Không | Không | 12 25 18 31 40 |
| (25, 18) | 25 > 18? Có | Có | 12 18 25 31 40 |
| (25, 31) | Không | Không | 12 18 25 31 40 |
| (31, 40) | Không | Không | 12 18 25 31 40 |

Lượt 0 có đổi chỗ nên cờ = True.

Lượt 1 so 3 cặp: (12, 18), (18, 25), (25, 31). Không cặp nào đổi chỗ, cờ = False, dừng.

Phép so sánh thật: 4 + 3 = **7**. Mã cũ báo **1** (đúng một lần đổi chỗ).

## 4. Insertion trên `[12, 25, 18, 31, 40]`

| Lượt `i` | key | Phép so `a[j] > key` | Lối ra của vòng dịch | So thật |
|---|---|---|---|---|
| 1 | 25 | a[0]=12 > 25? Không | So sai ngay (j = 0) | 1 |
| 2 | 18 | a[1]=25 > 18? Có, dịch. a[0]=12 > 18? Không | So sai (j = 0) | 2 |
| 3 | 31 | a[2]=25 > 31? Không | So sai ngay | 1 |
| 4 | 40 | a[3]=31 > 40? Không | So sai ngay | 1 |

Phép so sánh thật: **5**. Mã cũ báo **1** (chỉ lần dịch ở lượt 2).

Không lượt nào thoát vì `j < 0`, vì phần tử đầu là nhỏ nhất. Mọi lần thoát đều là so sai. Mã cũ chỉ đếm khi vòng tiếp tục, nên lần so làm vòng dừng bị bỏ sót.

## 5. Vì sao dòng xếp ngược trùng số đúng

Trên list xếp ngược, mọi phép so đều cho kết quả "đúng" (cần đổi chỗ hoặc dịch):

- Bubble: mỗi phép so dẫn đến một lần đổi chỗ, nên số đổi chỗ = số phép so = 10.
- Insertion: mỗi phép so dẫn đến một lần dịch, và vòng dừng do `j < 0` nên không có phép so nào làm vòng dừng. Số dịch = số phép so = 10.

Hai đại lượng chỉ tách rời khi có phép so không dẫn đến thay đổi gì. Xếp ngược không có phép so nào như vậy, nên kiểm thử chỉ với list xếp ngược không phát hiện được lỗi đặt bộ đếm.

## 6. Sau khi sửa

Thay đổi trong `dem_so_sanh.py`:

- **Selection:** `dem += 1` đặt ngay trên `if a[j] < a[min_index]`, bên trong vòng trong.
- **Bubble:** `dem += 1` đặt ngay trên `if a[j] > a[j + 1]`, ra ngoài khối `if` đổi chỗ.
- **Insertion:** tách `while j >= 0 and a[j] > key` thành `while j >= 0:` với `dem += 1` và `if a[j] > key` (dịch) / `else: break`. Lần so sai làm vòng dừng được đếm. Khi `j` xuống −1 thì vòng dừng mà không có phép so nào, không đếm.

Kết quả chạy `python dem_so_sanh.py`:

```
Dữ liệu        Selection Bubble Insertion
đã xếp                10      4         4
gần xếp xong          10      7         5
xáo trộn              10      9         8
xếp ngược             10     10        10
```

Chọn thuật toán theo loại dữ liệu:

- **Đã xếp:** Insertion hoặc Bubble có cờ (cùng 4 = n − 1). Selection tốn 10 dù list đã xếp.
- **Gần xếp xong:** Insertion (5), Bubble (7), Selection (10). Nên dùng Insertion.
- **Xáo trộn:** Insertion (8), Bubble (9), Selection (10). Nên dùng Insertion.
- **Xếp ngược:** cả ba đều 10 phép so, không thuật toán nào hơn về mặt này. Nếu chi phí ghi đắt thì Selection tốt hơn, vì chỉ đổi chỗ tối đa n − 1 lần (4 lần ở đây, so với 10 của Bubble và Insertion).

## 7. Đếm cả điều kiện `j >= 0`

Nếu tính mỗi lần kiểm tra của vòng dịch, cả `j >= 0` lẫn `a[j] > key`:

- **Đã xếp:** mỗi lượt có một lần `j >= 0` (đúng) và một so sánh (sai), tổng 2(n − 1).
- **Xếp ngược:** lượt `i` có `i` lần `j >= 0` đúng và một lần sai khi `j = −1`, tổng (i + 1). Cộng n(n − 1)/2 phép so, tổng n² − 1.

Kết luận "gấp đôi n thì số đếm gấp 4 lần" không hoàn toàn đúng với mọi trường hợp:

- **Selection** (luôn n(n − 1)/2): tỉ lệ đúng là 2(2n − 1)/(n − 1). Từ n = 5 lên 10 là 10 → 45 (×4,5). Từ n = 100 lên 200 là 4950 → 19900 (×4,02). Tiệm cận ×4.
- **Bubble và Insertion, list đã xếp:** tăng tuyến tính, gấp đôi n thì số đếm gấp khoảng 2.
- **Bubble và Insertion, xếp ngược:** tăng bậc hai, tiệm cận ×4.

Việc đếm thêm `j >= 0` làm thay đổi số cụ thể (đã xếp: n − 1 thành 2(n − 1); xếp ngược: n(n − 1)/2 thành n² − 1) nhưng không đổi bậc tăng trưởng.

## 8. Bốn bộ dữ liệu thử

| Bộ dữ liệu | n | Selection | Bubble | Insertion |
|---|---|---|---|---|
| List rỗng | 0 | 0 | 0 | 0 |
| Một phần tử | 1 | 0 | 0 | 0 |
| 100 phần tử đã xếp | 100 | 4950 | 99 | 99 |
| 100 phần tử xếp ngược | 100 | 4950 | 4950 | 4950 |

Các giá trị này đã được chạy kiểm chứng bằng `dem_so_sanh.py` đã sửa.
