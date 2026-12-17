# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | _items sau thao tác | Trả về |
|---|---|---|
| push("TH01") | ["TH01"] | None |
| push("TH02") | ["TH01", "TH02"] | None |
| push("TH03") | ["TH01", "TH02", "TH03"] | None |
| peek() | ["TH01", "TH02", "TH03"] | "TH01" |
| pop() | ["TH02", "TH03"] | "TH01" |
| peek() | ["TH02", "TH03"] | "TH02" |
| pop() | ["TH03"] | "TH02" |
| pop() | [] | "TH03" |
| peek() | [] | Lỗi IndexError: list index out of range |

Trong mã cũ, thùng bị coi là "trên cùng" là `TH01` (phần tử ở chỉ số 0, tức thùng đặt đầu tiên nằm dưới đáy chồng).

## 2. Đỉnh ở đầu hay cuối list; push và pop

Mã hiện tại dùng `append` để thêm vào **cuối** list, nhưng lại dùng `pop(0)` và `_items[0]` để lấy và xem ở **đầu** list. Như vậy `push` và `pop` không làm việc ở cùng một đầu mà ở hai đầu ngược nhau, biến cấu trúc thành hàng đợi (vào trước ra trước - FIFO).

Để có quy tắc "vào sau, ra trước" (LIFO), cả `push`, `pop` và `peek` bắt buộc phải cùng thao tác ở một đầu duy nhất (với list Python là **cuối list**: `append`, `pop()`, `_items[-1]`).

## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa

- Trước khi sửa (`pop(0)`): với chồng n thùng, một lần `pop(0)` xóa ở đầu list nên phải dịch toàn bộ `n - 1` tham chiếu phía sau sang trái -> O(n). Lấy hết cả chồng n thùng dịch `(n - 1) + (n - 2) + ... + 1 + 0 = n * (n - 1) / 2` tham chiếu -> O(n^2).
- Sau khi sửa (`pop()`): lấy phần tử ở cuối list nên không phải dịch tham chiếu nào (0 lần dịch) -> O(1). Lấy hết cả chồng n thùng chỉ tốn O(n).

## 4. peek trên chồng rỗng

Trong mã cũ, `peek()` gọi thẳng `return self._items[0]` mà không kiểm tra `self.is_empty()`. Khi `_items` rỗng (`[]`), Python ném ra lỗi mặc định `IndexError: list index out of range`.

Sửa theo đặc tả: kiểm tra rỗng trước rồi mới trả về phần tử cuối:

```python
def peek(self):
    if self.is_empty():
        raise IndexError("ngăn xếp rỗng")
    return self._items[-1]
```

## 5. Các thứ tự lấy ra có thể với 3 thùng

Nếu xếp lần lượt `TH01`, `TH02`, `TH03` và được xếp - lấy xen kẽ thì có 5 thứ tự lấy ra hợp lệ:
1. `TH01, TH02, TH03` (push TH01, pop, push TH02, pop, push TH03, pop)
2. `TH01, TH03, TH02` (push TH01, pop, push TH02, push TH03, pop, pop)
3. `TH02, TH01, TH03` (push TH01, push TH02, pop, pop, push TH03, pop)
4. `TH02, TH03, TH01` (push TH01, push TH02, pop, push TH03, pop, pop)
5. `TH03, TH02, TH01` (push TH01, push TH02, push TH03, pop, pop, pop)

(Thứ tự duy nhất không thể xảy ra là `TH03, TH01, TH02` vì khi TH03 ra trước thì TH02 đang nằm trên TH01 nên TH02 phải ra trước TH01.)

Thứ tự `TH01, TH02, TH03` **có thể xảy ra** nếu nhân viên đặt từng thùng rồi lấy ra ngay trước khi đặt thùng tiếp theo.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng rỗng: `s = BoxStack()`, gọi `s.peek()` và `s.pop()` | Đều báo `IndexError("ngăn xếp rỗng")`, `is_empty() == True`, `size() == 0` | Đạt |
| Chồng 1 thùng: `push("TH01")`, `peek()`, `pop()` | `peek()` ra `"TH01"`, `pop()` ra `"TH01"`, sau đó `is_empty() == True` | Đạt |
| Push sau khi đã pop: push `TH01, TH02`, `pop()`, `push("TH09")`, `peek()` | `pop()` ra `"TH02"`, sau khi push `TH09` thì `peek()` ra `"TH09"` | Đạt |
| Peek liên tiếp hai lần trên `[TH01, TH02]` | Cả hai lần đều trả `"TH02"` và `size() == 2` | Đạt |

## 7. Đổi sang cài bằng chuỗi nút

Nếu đổi sang cài bằng danh sách liên kết đơn (chuỗi nút), đỉnh ngăn xếp nên đặt ở **`head`**.

Lý do: thao tác `push` (thêm trước `head`), `pop` (xóa `head`) và `peek` (đọc `head.value`) đều tốn O(1). Nếu đặt đỉnh ở `tail` thì mỗi lần `pop` phải duyệt từ `head` tới nút đứng ngay trước `tail`, tốn O(n).

Máy quét **không phải sửa gì**, vì mã máy quét chỉ gọi qua các phương thức công khai của `BoxStack` (`push`, `pop`, `peek`, `is_empty`, `size`), không phụ thuộc vào cách lưu trữ bên trong.
