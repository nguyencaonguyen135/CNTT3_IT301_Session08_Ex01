# Phân tích lỗi: đếm và tìm bài hát trong danh sách phát

## 1. Chạy tay count() trên danh sách bốn bài

| Vòng lặp | current trước vòng | total sau vòng | current sau vòng |
|---:|---|---:|---|
| 1 | ZM001 | 1 | ZM002 |
| 2 | ZM002 | 2 | ZM003 |
| 3 | ZM003 | 3 | ZM004 |

Vòng lặp dừng tại node ZM004 vì current.next là None, ZM004 chưa được đếm

## 2. Điều kiện đúng của vòng while trong count

Điều kiện phải là while current is not None. Nó cho phép xử lý node cuối, đồng thời dừng an toàn khi current là None

## 3. Vì sao empty.count() báo AttributeError? Sau khi sửa còn lỗi không?

Danh sách rỗng có head is None, nên current cũng là None. Phiên bản lỗi truy cập current.next và gây AttributeError. Với điều kiện current is not None, thân vòng lặp không chạy và count() trả về 0.

## 4. Trong find, biến nào bị dời đi? Sau find("ZM003"), head trỏ tới node nào?

Mã lỗi dời self.head ở mỗi vòng thay vì dùng con trỏ riêng. Khi tìm được ZM003 ở vị trí 2, head đã bị dời tới node ZM003

## 5. Các node ZM001, ZM002 còn trong bộ nhớ không? Còn đi tới được không?

Các node này không còn đi tới được từ Playlist.head; danh sách không còn giữ đường dẫn tới chúng nên chúng có thể được bộ thu gom rác thu hồi. Không được dời head trong thao tác tìm kiếm

## 6. Vì sao find("ZM999") trả về 2? Khi không tìm thấy phải trả về gì?

Sau lần tìm trước, head ở ZM003. Lần tìm ZM999 duyệt ZM003 rồi ZM004, sau đó trả về biến position có giá trị 2. Khi không tìm thấy, kết quả đúng phải là None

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

Con trỏ current đi qua từng node; self.head vẫn giữ nguyên kể cả khi tìm không thấy.

## 8. Big-O thời gian của count và find, kèm lý do

count là O(n) vì cần thăm từng node. find có trường hợp xấu nhất O(n) khi mã ở cuối hoặc không có, và tốt nhất O(1) khi mã ở node đầu. Cả hai chỉ dùng số biến phụ cố định nên bộ nhớ phụ là O(1).
