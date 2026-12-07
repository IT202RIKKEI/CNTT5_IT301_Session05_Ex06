# Phân tích lỗi: chèn điểm dừng vào lộ trình

Sau khi thêm 3 điểm `"Đón khách"`, `"Bến Thành"`, `"Sân bay"` bằng `append`, mảng nội bộ của `Route` có `_size = 3` và `_capacity = 4` với `_data = ["Đón khách", "Bến Thành", "Sân bay", None]`.

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Khi gọi `route.insert(1, "Chợ Lớn")`, vòng lặp `for j in range(index, self._size):` chạy từ `j = 1` đến `j = 2` (chiều từ trái sang phải), sau đó gán `self._data[1] = "Chợ Lớn"` và tăng `_size` thành `4`.

| Vòng (j) | Lệnh gán | `_data` sau vòng |
|---|---|---|
| `j = 1` | `self._data[2] = self._data[1]` | `["Đón khách", "Bến Thành", "Bến Thành", None]` |
| `j = 2` | `self._data[3] = self._data[2]` | `["Đón khách", "Bến Thành", "Bến Thành", "Bến Thành"]` |
| Sau vòng (gán tại `index = 1`) | `self._data[1] = "Chợ Lớn"` | `["Đón khách", "Chợ Lớn", "Bến Thành", "Bến Thành"]` |

**Vòng làm mất "Sân bay":** Vòng lặp đầu tiên (**`j = 1`**), vì lệnh `self._data[2] = self._data[1]` ghi đè `"Bến Thành"` lên ô chỉ số `2` trước khi `"Sân bay"` kịp được chuyển sang ô chỉ số `3`.

## 2. Vòng dịch đúng chiều; chạy tay lại

Để không ghi đè dữ liệu chưa kịp dời, vòng lặp phải đi **ngược từ cuối về** (`j` chạy từ `self._size` giảm dần về `index + 1`):

```python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

Chạy tay lại `route.insert(1, "Chợ Lớn")` từ trạng thái `["Đón khách", "Bến Thành", "Sân bay", None]` (`_size = 3, _capacity = 4`):

1. `j = 3`: gán `self._data[3] = self._data[2]` $\rightarrow$ `_data` thành `["Đón khách", "Bến Thành", "Sân bay", "Sân bay"]`, `moves = 1`.
2. `j = 2`: gán `self._data[2] = self._data[1]` $\rightarrow$ `_data` thành `["Đón khách", "Bến Thành", "Bến Thành", "Sân bay"]`, `moves = 2`.
3. Thoát vòng lặp, gán `self._data[1] = "Chợ Lớn"` và tăng `_size` thành `4` $\rightarrow$ `_data` thành `["Đón khách", "Chợ Lớn", "Bến Thành", "Sân bay"]`.

Tổng số lần dịch tham chiếu: **2 lần** (`moves = 2`), giữ nguyên đủ cả 4 điểm và không lặp `"Bến Thành"`.

## 3. Vì sao lần chèn thứ hai báo IndexError

* Sau lần chèn đầu tiên (`"Chợ Lớn"`), mảng có `_size = 4` và `_capacity = 4` (vùng lưu trữ đã đầy kín).
* Ở lần chèn thứ hai (`route.insert(-1, "Quận 3")`), mã hiện tại không kiểm tra `self._size == self._capacity` để gọi `self._resize(2 * self._capacity)`.
* Khi thực hiện gán vào chỉ số `4` (`self._data[4]`, vượt quá chỉ số lớn nhất hợp lệ `3` của list `_data` có độ dài `4`), Python phát sinh `IndexError: list assignment index out of range`.

## 4. Chỉ số âm

* **Trong mã hiện tại:** Không cộng thêm `self._size` khi `index < 0`. Với `index = -1`, `range(-1, 3)` không chạy bước dịch nào, rồi `self._data[-1] = value` ghi đè thẳng vào ô cuối cùng của mảng nội bộ `_data` thay vì chèn trước phần tử cuối cùng của lộ trình.
* **Theo đặc tả (`len = n`):**
  * `index = -1` quy đổi thành `n - 1` (chèn ngay trước phần tử cuối cùng hiện có).
  * `index = -99` (`< -n`) kẹp về `0` (chèn vào đầu lộ trình).

## 5. Số tham chiếu phải dịch; Big-O

Với lộ trình có `n = 6` điểm dừng (giả sử vùng lưu trữ đã đủ sức chứa):

| Chèn vào | Số tham chiếu dịch |
|---|---|
| `0` | `6` |
| `2` | `4` |
| `len` | `0` |

* **Trường hợp xấu nhất:** $O(n)$ — xảy ra khi chèn vào đầu lộ trình (phải dịch cả `n` phần tử sang phải) hoặc khi mảng đầy phải gọi `_resize` chép toàn bộ phần tử.
* **Trường hợp tốt nhất:** $O(1)$ — xảy ra khi chèn vào cuối lộ trình (`index >= len`) và mảng vẫn còn chỗ trống (không cần dịch phần tử nào).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng `Route()`, `insert(0, "Đón khách")` | Lộ trình `['Đón khách']`, độ dài `1`, `moves = 0` | Đạt: `['Đón khách']`, độ dài `1`, `moves = 0` |
| Chèn khi đầy (`_size == _capacity = 4`), `insert(2, "Giữa")` | Tự mở rộng `_capacity` lên `8`, dịch 2 phần tử, không `IndexError` | Đạt: `_capacity = 8`, chèn đúng vị trí và không lỗi |
| Chỉ số âm (`insert(-1, "Quận 3")` và `insert(-99, "Đầu")`) | `-1` chèn trước điểm cuối; `-99` chèn vào đầu lộ trình | Đạt: chèn đúng vị trí trước cuối và đầu lộ trình |
| Chỉ số vượt (`insert(99, "Về nhà")` khi `len = 6`) | Chèn vào cuối lộ trình (chỉ số `6`), độ dài tăng thành `7`, `moves = 0` | Đạt: `['Đổ xăng', 'Đón khách', 'Chợ Lớn', 'Bến Thành', 'Quận 3', 'Sân bay', 'Về nhà']`, độ dài `7` |