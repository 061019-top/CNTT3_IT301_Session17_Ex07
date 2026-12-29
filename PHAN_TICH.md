# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

Danh sách đầu vào (6 chuyến, viết gọn dạng `Mã(giá)` theo thứ tự giờ):

`[FT101(250), FT108(290), FT102(310), FT103(250), FT110(275), FT105(290)]`

**Cây chia (`mid = len(a) // 2`):**

```text
[FT101(250), FT108(290), FT102(310), FT103(250), FT110(275), FT105(290)]
├── Trái: [FT101(250), FT108(290), FT102(310)]
│   ├── [FT101(250)]
│   └── [FT108(290), FT102(310)]
│       ├── [FT108(290)]
│       └── [FT102(310)]
└── Phải: [FT103(250), FT110(275), FT105(290)]
    ├── [FT103(250)]
    └── [FT110(275), FT105(290)]
        ├── [FT110(275)]
        └── [FT105(290)]
```

**Các lần trộn của mã hiện tại (dùng dấu `<`):**

1. Trộn `[FT108(290)]` và `[FT102(310)]`:
   - `290 < 310` (Đúng) → `[FT108(290), FT102(310)]`.
2. Trộn `[FT101(250)]` và `[FT108(290), FT102(310)]`:
   - `250 < 290` (Đúng) → `[FT101(250), FT108(290), FT102(310)]`.
3. Trộn `[FT110(275)]` và `[FT105(290)]`:
   - `275 < 290` (Đúng) → `[FT110(275), FT105(290)]`.
4. Trộn `[FT103(250)]` và `[FT110(275), FT105(290)]`:
   - `250 < 275` (Đúng) → `[FT103(250), FT110(275), FT105(290)]`.
5. Trộn cuối cùng giữa `left = [FT101(250), FT108(290), FT102(310)]` và `right = [FT103(250), FT110(275), FT105(290)]`:
   - So sánh `FT101(250)` và `FT103(250)`: `250 < 250` là **Sai** → vào nhánh `else`, lấy `FT103(250)` trước.
   - So sánh `FT101(250)` và `FT110(275)`: `250 < 275` (Đúng) → lấy `FT101(250)`.
   - So sánh `FT108(290)` và `FT110(275)`: `290 < 275` (Sai) → lấy `FT110(275)`.
   - So sánh `FT108(290)` và `FT105(290)`: `290 < 290` là **Sai** → vào nhánh `else`, lấy `FT105(290)` trước `FT108(290)`.
   - Nối phần còn lại của `left`: `FT108(290)`, `FT102(310)`.
   - **Kết quả của mã hiện tại:** `[FT103(250), FT101(250), FT110(275), FT105(290), FT108(290), FT102(310)]` (cả hai cặp cùng giá là `FT101/FT103` và `FT108/FT105` đều bị đảo ngược thứ tự giờ).

## 2. Lần trộn đưa FT103 lên trước

- `FT103` bị đưa lên trước `FT101` tại **lần trộn cuối cùng (ở gốc cây chia)**, khi trộn `left = [FT101(250), FT108(290), FT102(310)]` với `right = [FT103(250), FT110(275), FT105(290)]`.
- Phép so sánh quyết định điều đó là `if key(left[i]) < key(right[j]):` tại bước đầu tiên (`i = 0, j = 0`): `250 < 250` cho kết quả `False`, nên chương trình rẽ sang nhánh `else` và đưa `right[0]` (`FT103`) vào `result` trước `left[0]` (`FT101`).

## 3. Tính ổn định và dấu so sánh

- **Phát biểu tính ổn định (stability):** Một thuật toán sắp xếp được gọi là ổn định nếu hai phần tử có khóa bằng nhau luôn giữ nguyên thứ tự tương đối như trong danh sách ban đầu sau khi sắp xếp.
- **Vị trí cần tính ổn định trong vòng trộn:** Tại bước so sánh phần tử đầu hai nửa đã sắp là `left[i]` (nằm trước trong danh sách gốc) và `right[j]` (nằm sau trong danh sách gốc). Khi `key(left[i]) == key(right[j])`, thuật toán **bắt buộc phải chọn `left[i]` trước**.
- **Vì sao dấu `<` làm mất tính ổn định:** Khi hai khóa bằng nhau, `key(left[i]) < key(right[j])` trả về `False`, khiến hàm rơi vào `else` và lấy `right[j]` (chuyến muộn hơn) đặt trước `left[i]` (chuyến sớm hơn), làm đảo ngược thứ tự ban đầu. Chỉ cần sửa thành `<=` (`if key(left[i]) <= key(right[j]):`) thì mọi phần tử ở `left` có khóa bằng `right` đều được ưu tiên lấy trước, khôi phục tính ổn định.

## 4. Vì sao lỗi không lộ ra khi giá khác nhau

Khi mọi chuyến trong danh sách đều có giá khác nhau đôi một, không bao giờ xảy ra trường hợp `key(left[i]) == key(right[j])`. Khi hai số khác nhau, phép so sánh `<` và `<=` cho kết quả boolean hoàn toàn giống nhau, nên nhánh `else` chỉ chạy khi `key(left[i]) > key(right[j])` — lúc đó lấy `right[j]` là hoàn toàn đúng.

## 5. Lát cắt với k âm và cách sửa

- Với `k = -1`, lát cắt `ranked[:k]` là `ranked[:-1]`: trong Python, chỉ số âm `-1` nghĩa là dừng trước phần tử cuối cùng 1 vị trí, nên `ranked[:-1]` trả về **5 phần tử đầu tiên của `ranked`** (chỉ bỏ phần tử đắt nhất cuối cùng `FT102`), thay vì list rỗng. Ở mã cũ, nó cho ra `['FT103', 'FT101', 'FT110', 'FT105', 'FT108']`.
- Với `k = 0`, `ranked[:0]` trả về `[]` (đúng).
- **Cách sửa:** Trong `cheapest(trips, k)`, thêm kiểm tra ở đầu hàm: nếu `k <= 0:` thì `return []` ngay lập tức (vừa đúng đặc tả cho mọi `k <= 0`, vừa không cần tốn chi phí sắp xếp).

## 6. Dùng sorted thay thế

- **Có**, nếu thay `merge_sort_by` bằng `sorted(trips, key=lambda t: t[1])`, kết quả vẫn giữ đúng quy định cùng giá thì chuyến sớm đứng trước.
- **Vì sao:** Hàm `sorted()` (và `.sort()`) của Python sử dụng thuật toán **Timsort**, được thiết kế và đảm bảo là **ổn định (stable)**. Vì `trips` ban đầu đã xếp theo giờ tăng dần, Timsort sẽ giữ nguyên thứ tự giờ của các chuyến có cùng giá `t[1]`. (Tuy nhiên đề bài yêu cầu tự cài Merge sort và cấm dùng `sort()`, `sorted()`).

## 7. Độ phức tạp và ý tưởng khi k nhỏ

- **Độ phức tạp của `cheapest(trips, k)` với $n$ chuyến (khi $k > 0$):**
  - **Thời gian:** $O(n \log n)$ do `merge_sort_by` chia đôi mảng qua $\log_2 n$ tầng, mỗi tầng trộn tốn $O(n)$ (lát cắt `ranked[:k]` và list comprehension lấy tối đa $\min(k, n)$ phần tử tốn $O(\min(k, n)) \le O(n)$).
  - **Bộ nhớ phụ:** $O(n)$ để chứa các mảng con khi cắt `a[:mid]`, `a[mid:]`, danh sách `result` ở mỗi bước trộn, cộng thêm $O(\log n)$ ngăn xếp đệ quy (tổng bộ nhớ phụ $O(n)$).
- **Ý tưởng giảm việc khi $k$ rất nhỏ (ví dụ $k = 3$) và $n$ lớn:**
  - Không cần sắp xếp toàn bộ $n$ chuyến. Có thể duy trì một **max-heap kích thước $k$** (so sánh theo cặp `(giá, chỉ_số_ban_đầu)` để bảo toàn thứ tự giờ khi cùng giá): duyệt một lượt $n$ chuyến, nếu chưa đủ $k$ chuyến hoặc chuyến hiện tại nhỏ hơn đỉnh heap thì đẩy vào và bỏ đỉnh lớn nhất; cuối cùng lấy $k$ chuyến trong heap xếp tăng dần. Cách này chỉ tốn thời gian $O(n \log k)$ và bộ nhớ phụ $O(k)$ (với $k = 3$ gần như $O(n)$). Hoặc biến danh sách thành min-heap tại chỗ theo `(giá, chỉ_số_ban_đầu)` trong $O(n)$ rồi lấy ra $k$ phần tử đầu trong $O(k \log n)$.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `k = 0`: `cheapest(TRIPS, 0)` | `[]` | `[]` |
| `k > số chuyến`: `cheapest(TRIPS, 10)` | `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` | `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` |
| List rỗng: `cheapest([], 3)` | `[]` | `[]` |
| Ba chuyến cùng giá: `cheapest([('06:00', 250, 'FT201'), ('08:30', 250, 'FT202'), ('11:45', 250, 'FT203')], 3)` | `['FT201', 'FT202', 'FT203']` | `['FT201', 'FT202', 'FT203']` |
