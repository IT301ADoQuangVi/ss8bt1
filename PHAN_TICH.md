# Phân tích lỗi: đếm và tìm bài hát trong danh sách phát

## 1. Chạy tay count() trên danh sách bốn bài

Danh sách ban đầu:

`ZM001 -> ZM002 -> ZM003 -> ZM004 -> None`

Code cũ khởi tạo `total = 0`, `current = head` và dùng điều kiện `current.next is not None`.

| Vòng lặp | current trước vòng | total sau khi cộng | current sau khi di chuyển |
|---|---|---:|---|
| 1 | ZM001 | 1 | ZM002 |
| 2 | ZM002 | 2 | ZM003 |
| 3 | ZM003 | 3 | ZM004 |

Vòng lặp dừng khi `current` đang ở node `ZM004`, vì `current.next` của node cuối là `None`. Node `ZM004` chưa được đếm, do điều kiện kiểm tra khiến thân vòng lặp không chạy khi current ở node cuối. Vì vậy kết quả chỉ là 3 thay vì 4.

## 2. Điều kiện đúng của vòng while trong count

Đổi điều kiện thành:

```python
while current is not None:
```

Điều kiện này cho phép xử lý tất cả node, bao gồm node cuối. Sau mỗi vòng lặp, current chuyển sang node tiếp theo; khi vượt qua node cuối, current trở thành `None` và vòng lặp dừng.

## 3. Vì sao empty.count() báo AttributeError? Sau khi sửa còn lỗi không?

Danh sách mới tạo có `self.head = None`, nên `current = self.head` cũng bằng `None`. Code cũ kiểm tra `current.next`, tức là truy cập thuộc tính `next` của `None`, dẫn đến `AttributeError: 'NoneType' object has no attribute 'next'`.

Sau khi đổi điều kiện thành `current is not None`, với danh sách rỗng điều kiện sai ngay từ đầu. Vòng lặp không chạy và phương thức trả về `total = 0`, không còn lỗi.

## 4. Trong find, biến nào bị dời đi? Sau find("ZM003"), head trỏ tới node nào?

Code cũ đang di chuyển trực tiếp `self.head` bằng lệnh:

```python
self.head = self.head.next
```

Khi gọi `find("ZM003")`, head lần lượt đi từ ZM001 sang ZM002 rồi sang ZM003. Hàm tìm thấy mã bài tại vị trí 2 và trả về ngay, nên lúc đó `head` đang trỏ tới node `ZM003`.

## 5. Các node ZM001, ZM002 còn trong bộ nhớ không? Còn đi tới được không?

Hai node ZM001 và ZM002 không còn được nối tới từ `head` hiện tại, vì head đã bị dời tới ZM003. Chương trình không còn đường truy cập tới hai node này thông qua danh sách phát. Nếu không còn tham chiếu nào khác giữ chúng, chúng có thể được bộ thu gom rác giải phóng khỏi bộ nhớ. Vì vậy không được thay đổi head khi chỉ duyệt hoặc tìm kiếm.

## 6. Vì sao find("ZM999") trả về 2? Khi không tìm thấy phải trả về gì?

Sau lần tìm ZM003, head đã trỏ tới ZM003. Lần tìm ZM999 chỉ duyệt hai node còn truy cập được là ZM003 và ZM004. Khi hết danh sách, biến `position` đã tăng lên 2. Code cũ trả về `position`, nên kết quả là 2 dù không tìm thấy mã bài.

Khi không tìm thấy, phương thức phải trả về `None` để phân biệt rõ với vị trí hợp lệ (có thể là 0, 1, 2, ...).

## 7. Vòng lặp của find viết lại với biến current

```python
position = 0
current = self.head
while current is not None:
    if current.value == code:
        return position
    current = current.next
    position += 1
return None
```

Biến `current` được dùng để duyệt từng node, còn `self.head` luôn giữ nguyên node đầu tiên. Nếu tìm thấy thì trả về vị trí; nếu duyệt hết danh sách mà không thấy thì trả về `None`.

## 8. Big-O thời gian của count và find, kèm lý do

- `count()`: O(n), vì trong mọi trường hợp phải duyệt qua toàn bộ n node để đếm đủ số bài.
- `find()`: O(n) trong trường hợp xấu nhất, vì có thể phải duyệt hết n node mới tìm thấy bài ở cuối hoặc kết luận không tồn tại. Trường hợp tốt nhất là O(1) nếu bài cần tìm nằm ngay ở node đầu.

Cả hai phương thức chỉ dùng một số biến phụ (`current`, `total`, `position`), không tạo cấu trúc dữ liệu phụ theo số lượng node, nên độ phức tạp bộ nhớ phụ là O(1).
