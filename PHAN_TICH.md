# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Sau 3 lần gọi `enqueue` (`TK101`, `TK102`, `TK103`) trên mã cũ (nhánh `else:` thiếu `self.tail = node`):
- Lần 1 (`TK101`): `head = TK101`, `tail = TK101` (`TK101 -> None`).
- Lần 2 (`TK102`): gán `TK101.next = TK102`, nhưng **`tail` vẫn đứng yên ở `TK101`** (`TK101 -> TK102 -> None`).
- Lần 3 (`TK103`): gán đè `TK101.next = TK103`, `tail` vẫn ở `TK101`.

```text
head ──┐
       ▼
    [TK101] ──▶ [TK103] ──▶ None       (nút [TK102] bị mất liên kết, không còn ai trỏ tới)
       ▲
tail ──┘                               _size = 3
```

- **Vì sao `TK102` bị mất?** Vì `enqueue` không cập nhật `self.tail = node` trong nhánh `else`, nên khi thêm `TK103`, lệnh `self.tail.next = node` ghi đè thẳng lên `TK101.next`, cắt đứt liên kết tới `TK102`.

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

- **Sửa `enqueue`:** Thêm `self.tail = node` ở cuối nhánh `else`:

```python
        else:
            self.tail.next = node
            self.tail = node
```

- **Vì sao sau khi sửa `enqueue`, `peek()` lại trả sai đơn?** Trong mã cũ, `peek()` viết nhầm `return self.tail.value`. Trước khi sửa `enqueue`, `tail` bị kẹt ở `TK101` nên `peek()` vô tình in ra đúng `TK101`; sau khi sửa `enqueue`, `tail` tiến tới `TK103`, làm `peek()` trả sai thành đơn cuối hàng (`TK103`) thay vì đơn đầu hàng (`TK101`).
- **Sửa `peek`:** Đổi thành `return self.head.value`.

## 3. Hàng rỗng rồi thêm 2 đơn

Giả sử đã sửa `enqueue` và `peek`, nhưng chưa sửa `dequeue` (thiếu `if self.head is None: self.tail = None`):

| Bước | `head` | `tail` | Chuỗi nút |
|---|---|---|---|
| Sau `dequeue` lấy `TK101`, `TK102` | `TK103` | `TK103` | `TK103 -> None` |
| Sau `dequeue` lấy `TK103` | `None` | `TK103` *(trỏ nhầm nút cũ)* | `head` là `None`, `tail` còn giữ `TK103` |
| `enqueue("TK104")` | `None` | `TK104` | `if self.tail is None:` là `False` $\rightarrow$ gắn `TK103.next = TK104`, còn **`head` vẫn là `None`** |
| `enqueue("TK105")` | `None` | `TK105` | Gắn `TK104.next = TK105`, **`head` vẫn là `None`** |

Kết quả là khi gọi `dequeue()` để lấy `TK104`, hàm kiểm tra `if self.head is None:` nên văng `IndexError("hàng đợi rỗng")` dù `_size == 2`.

## 4. Sửa dequeue; tail is None

- **Sửa `dequeue`:** Ngay sau `self.head = self.head.next`, thêm:

```python
        if self.head is None:
            self.tail = None
```

- **Vì sao `enqueue` dựa vào `tail is None` để nhận biết hàng rỗng?** Khi giữ bất biến "hàng rỗng $\Leftrightarrow$ cả `head` và `tail` đều bằng `None`", kiểm tra `self.tail is None` đồng nghĩa hàng đang rỗng (gán cả `head = tail = node`), đồng thời đảm bảo ở nhánh `else:` thì `self.tail` chắc chắn khác `None` nên phép gán `self.tail.next = node` luôn hợp lệ.
- **Vì sao test có sẵn kiểm tra `q.tail is None` ngay sau khi lấy hết dù `dequeue` lúc đó vẫn trả đúng `"A"`?** Vì khi vừa lấy hết hàng, kết quả trả về `"A"` của chính lần `dequeue` đó vẫn đúng; nhưng nếu quên đặt `q.tail = None`, nút `"A"` vẫn bị `tail` giữ tham chiếu (không thu hồi được bộ nhớ) và **mọi lần `enqueue` sau đó sẽ bị hỏng** (không cập nhật `head`).

## 5. Big-O; nếu không có tail

| Thao tác | Big-O thời gian | Bộ nhớ phụ | Ghi chú |
|---|---:|---:|---|
| `enqueue(order)` | $O(1)$ | $O(1)$ | Gắn trực tiếp sau `tail` |
| `dequeue()` | $O(1)$ | $O(1)$ | Lấy và dịch `head` sang `head.next` |
| `peek()` | $O(1)$ | $O(1)$ | Đọc trực tiếp `head.value` |
| `size()` | $O(1)$ | $O(1)$ | Đọc trực tiếp biến `_size` |

- **Nếu không có `tail`:** `enqueue` phải duyệt từ `head` đến nút cuối cùng để nối nút mới, nên chi phí tăng từ $O(1)$ lên **$O(n)$**.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng 1 đơn: `enqueue("A")`, `peek()`, `dequeue()` | `peek() == "A"`, `dequeue() == "A"`, `size() == 0`, `tail is None` | Đúng (`"A"`, `"A"`, `0`, `tail is None`) |
| Lấy hết rồi thêm lại: `enqueue("A")`, `dequeue()`, `enqueue("X")`, `enqueue("Y")` | `dequeue()` lần lượt `"X"`, `"Y"` | Đúng (`"X"`, `"Y"`) |
| `peek` khi rỗng (`PackingQueue().peek()`) | Báo `IndexError("hàng đợi rỗng")` | Đúng (`IndexError("hàng đợi rỗng")`) |
| Thêm xen kẽ lấy: `enqueue("A")`, `enqueue("B")`, `dequeue()`, `enqueue("C")`, `peek()`, `dequeue()`, `dequeue()` | Trả `"A"`, `peek() == "B"`, rồi `"B"`, `"C"` | Đúng (`"A"`, `"B"`, `"B"`, `"C"`) |
