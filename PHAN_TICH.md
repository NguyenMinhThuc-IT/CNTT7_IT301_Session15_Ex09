# Phân tích và thiết kế: bảng xếp hạng shop

## 1. Input / Output

| Phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add(code, rating)` | `code`: `str` (có thể viết thường, dư khoảng trắng); `rating`: `int \| float` trong đoạn `[0, 5]`. | Chuỗi `"Đã thêm <MÃ>: <điểm> sao"`, shop được chèn vào đúng hạng trong bảng. | **Bẫy 1 (mã sai/khác kiểu):** `" sl103 "` chuẩn hóa thành `"SL103"`; mã sai trả `"Mã không hợp lệ: <MÃ>"`. **Bẫy 2 (cùng điểm):** mã nhỏ hơn đứng trước. **Bẫy 3 (điểm ngoài `[0, 5]`):** `"Điểm không hợp lệ: <điểm>"`. **Trùng mã:** `"Shop đã có: <MÃ>"`. |
| `update(code, rating)` | `code`: `str`; `rating`: `int \| float` trong đoạn `[0, 5]`. | Chuỗi `"Đã cập nhật <MÃ>: <điểm cũ> -> <điểm mới> sao"`, shop được đưa về đúng hạng mới. | **Bẫy 3 (điểm sai):** kiểm tra trước khi tra shop, trả `"Điểm không hợp lệ: <điểm>"`. **Không có shop:** `"Không có shop <MÃ>"`. **Bẫy 4 (đổi điểm làm đổi hạng):** không xuất hiện hai lần, tổng số shop giữ nguyên. |
| `top(k)` | `k`: `int` (số lượng shop đầu bảng cần lấy). | `list[str]` gồm `k` dòng dạng `"1. <MÃ> <điểm> sao"`. | **`k <= 0` hoặc bảng rỗng:** trả về `[]`. **`k > n`:** trả về toàn bộ bảng `n` dòng. |
| `rank_of(code)` | `code`: `str`. | Chuỗi `"<MÃ> đứng thứ <hạng>/<n>"`. | **Bẫy 1:** chuẩn hóa trước khi tra. **Không có shop:** `"Không có shop <MÃ>"`. |

## 2. Thiết kế dữ liệu và hàm so sánh

- **Cấu trúc lưu trữ:**
  1. `self._board` (`list[tuple[str, float]]`): lưu danh sách các cặp `(code, rating)` luôn ở trạng thái **đã sắp xếp sẵn** theo thứ tự xếp hạng để `top(k)` và `rank_of(code)` dùng trực tiếp.
  2. `self._ratings` (`dict[str, float]`): bảng băm ánh xạ `code -> rating` hiện tại để kiểm tra "shop đã có chưa" và lấy `old_rating` trong trung bình **$O(1)$**.

- **Hàm so sánh "cặp `a` đứng trước cặp `b`":**
  - **Bằng lời:** So sánh điểm đánh giá trước; shop nào có điểm cao hơn sẽ đứng trước. Nếu hai shop bằng điểm nhau thì so sánh chuỗi mã shop theo thứ tự từ điển, mã nhỏ hơn đứng trước.
  - **Mã giả:**
```text
HÀM comes_before(a, b):
    NẾU a.rating != b.rating THÌ
        TRẢ VỀ a.rating > b.rating
    TRẢ VỀ a.code < b.code
```

## 3. Giải thuật update từng bước và lưu đồ

- **Các bước của `update(code, rating)`:**
  - **B1:** Kiểm tra `rating` có phải số (không phải `bool`) nằm trong `[0, 5]` không. Nếu sai, trả về `"Điểm không hợp lệ: <rating>"`.
  - **B2:** Chuẩn hóa `norm_code = normalize(code)`.
  - **B3:** Kiểm tra `norm_code` có trong `self._ratings` không. Nếu không, trả về `"Không có shop <norm_code>"`.
  - **B4:** Lưu `old_rating = self._ratings[norm_code]`, cập nhật `self._ratings[norm_code] = rating`.
  - **B5:** Gỡ bỏ cặp cũ có mã `norm_code` ra khỏi `self._board` (dịch trái các phần tử phía sau rồi `pop()`).
  - **B6:** Chèn cặp mới `(norm_code, rating)` vào đúng vị trí trong `self._board` bằng một lượt Insertion sort (dịch phải các phần tử đứng sau rồi gán).
  - **B7:** Trả về `"Đã cập nhật <norm_code>: <old_rating> -> <rating> sao"`.

- **Lưu đồ:**
```text
[Bắt đầu]
   |
   v
<0 <= rating <= 5?> --Sai--> [Trả "Điểm không hợp lệ"] --> [Kết thúc]
   | Đúng
   v
[norm_code = normalize(code)]
   |
   v
<norm_code trong _ratings?> --Sai--> [Trả "Không có shop"] --> [Kết thúc]
   | Đúng
   v
[Lưu old_rating, cập nhật _ratings[norm_code] = rating]
   |
   v
[Xóa cặp cũ khỏi _board]
   |
   v
[Chèn (norm_code, rating) vào _board theo thứ tự]
   |
   v
[Trả "Đã cập nhật ..."] --> [Kết thúc]
```

- **Vì sao phải bỏ shop khỏi bảng trước khi chèn lại:**
  Nếu không xóa cặp cũ `(code, old_rating)` mà chèn thẳng cặp mới `(code, new_rating)` vào `self._board`, cùng một shop sẽ xuất hiện **hai lần** ở hai hạng khác nhau và làm tăng sai tổng số shop `len(_board)` (vi phạm Bẫy 4).

## 4. Chạy tay bảy lệnh add

| Lệnh | Thông báo | Bảng sau lệnh (`self._board`) |
|---|---|---|
| 1. `add("SL101", 4.6)` | `"Đã thêm SL101: 4.6 sao"` | `[("SL101", 4.6)]` |
| 2. `add("SL102", 4.9)` | `"Đã thêm SL102: 4.9 sao"` | `[("SL102", 4.9), ("SL101", 4.6)]` |
| 3. `add(" sl103 ", 4.6)` | `"Đã thêm SL103: 4.6 sao"` | `[("SL102", 4.9), ("SL101", 4.6), ("SL103", 4.6)]` |
| 4. `add("SL1A4", 4.0)` | `"Mã không hợp lệ: SL1A4"` | `[("SL102", 4.9), ("SL101", 4.6), ("SL103", 4.6)]` |
| 5. `add("SL104", 5.3)` | `"Điểm không hợp lệ: 5.3"` | `[("SL102", 4.9), ("SL101", 4.6), ("SL103", 4.6)]` |
| 6. `add("SL101", 3.0)` | `"Shop đã có: SL101"` | `[("SL102", 4.9), ("SL101", 4.6), ("SL103", 4.6)]` |
| 7. `add("SL105", 3.8)` | `"Đã thêm SL105: 3.8 sao"` | `[("SL102", 4.9), ("SL101", 4.6), ("SL103", 4.6), ("SL105", 3.8)]` |

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `add(" sl101 ", 3.0)` khi đã có `SL101` *(Bẫy 1)* | `"Shop đã có: SL101"` | `"Shop đã có: SL101"` |
| `add("SL1A4", 4.0)` và `add("SL10", 4.0)` *(Bẫy 1)* | `"Mã không hợp lệ: SL1A4"`, `"Mã không hợp lệ: SL10"` | `"Mã không hợp lệ: SL1A4"`, `"Mã không hợp lệ: SL10"` |
| `add("SL109", 4.6), add("SL101", 4.6), add("SL105", 4.6)` *(Bẫy 2)* | `top(3) == ["1. SL101 4.6 sao", "2. SL105 4.6 sao", "3. SL109 4.6 sao"]` | Khớp hoàn toàn |
| `add("SL104", 5.3)` và `update("SL101", 7)` *(Bẫy 3)* | `"Điểm không hợp lệ: 5.3"`, `"Điểm không hợp lệ: 7"` | Khớp hoàn toàn |
| `update("SL103", 5.0)` từ cuối lên đầu *(Bẫy 4)* | `"Đã cập nhật SL103: 3.0 -> 5.0 sao"`, `rank_of("SL103") == "SL103 đứng thứ 1/3"` | Khớp hoàn toàn |
| `1.000` shop + `2.000` lần `update` ngẫu nhiên *(Bẫy 5)* | Xong `< 3 giây`, `top(5)` khớp hoàn toàn `sorted()` và `len(top(5000)) == 1000` | Đạt chuẩn (`< 0.5s`) |

## 6. Độ phức tạp

Gọi $n$ là số shop hiện có trong bảng xếp hạng:

| Phương thức | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `add(code, rating)` | **$O(n)$** trong trường hợp xấu nhất/trung bình (kiểm tra trùng trong `_ratings` tốn $O(1)$, chèn theo 1 lượt Insertion sort dịch tối đa $n$ phần tử). | **$O(n)$** tổng thể cho `_board` và `_ratings` ($O(1)$ phụ mỗi lần gọi). |
| `update(code, rating)` | **$O(n)$** (tra `_ratings` tốn $O(1)$, xóa cũ dịch trái tối đa $n$ phần tử và chèn lại dịch phải tối đa $n$ phần tử). | **$O(1)$** biến phụ tại chỗ. |
| `top(k)` | **$O(\min(k, n))$** (chỉ cắt trực tiếp `min(k, n)` phần tử đầu của `_board` đã xếp sẵn). | **$O(\min(k, n))$** cho danh sách chuỗi kết quả. |
| `rank_of(code)` | **$O(n)$** (tra tồn tại trong `_ratings` tốn $O(1)$, duyệt tìm vị trí mã trong `_board` tốn tối đa $n$ bước). | **$O(1)$**. |

- **So với cách xếp lại cả bảng bằng Insertion sort sau mỗi lần cập nhật:**
  Xếp lại toàn bộ $n$ shop bằng Insertion sort tốn **$O(n^2)$** cho *mỗi* lần `update`. Ngược lại, nhờ giữ `_board` luôn ở trạng thái đã xếp và chỉ chèn lại duy nhất shop vừa đổi điểm, mỗi lần `update` chỉ tốn **$O(n)$** (nhanh hơn gấp $n$ lần), giúp xử lý `2.000` lần cập nhật trên `1.000` shop dễ dàng dưới `3 giây`.