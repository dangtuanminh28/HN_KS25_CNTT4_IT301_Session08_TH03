# Phân tích và thiết kế: đặt cọc CellphoneS

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | choice_mini(str) <br> Menu phụ: Chức năng 2: vị trí(int) | Menu phụ: <br> - Chức năng 1: In ra vị trí từ đầu đến cuối và tổng số khách <br> - Chức năng 2: In 3 khách từ vị trí người dùng nhập | Nhập sai menu phụ: "Lựa chọn không hợp lệ." <br> Danh sách rỗng: "Lỗi: Danh sách đặt cọc đang trống". Vị trí không phải số nguyên: "Lỗi: Vị trí phải là số nguyên". Vị trí không hợp lệ: "Lỗi: Vị trí phải từ 1 đến (n)"|
| 2 | mã(str) | In ra: "Đã nhận cọc của (mã), vị trí (pos)"| Danh sách trống: "Danh sách đặt cọc đang trống" <br> Vị trí âm: "Vị trí phải là số nguyên" <br> Vị trí ngoài: "Vị trí phải từ 1 đến <largest>"|
| 3 | mã(str), vị trí(int) | In ra: "Đã chèn (mã) vào vị trí (pos)."| Vị trí sai: "Lỗi: Vị trí phải là số nguyên" hoặc "Lỗi: Vị trí phải từ 1 đến <n + 1>"|
| 4 | vị trí(int) | In ra: " (mã, vị trí)"| Danh sách trống: "Danh sách đặt cọc đang trống" <br> Vị trí âm: "Vị trí phải là số nguyên" <br> Vị trí ngoài: "Vị trí phải từ 1 đến <largest>"|
| 5 | Không có | In ra: "Đã lưu danh sách đặt cọc. Tạm biệt!"| Nhập sai chức năng: "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."|


## 2. Luồng chương trình
- Tạo customers bằng make_list(), rồi lặp: in menu, đọc lựa chọn
    - Lựa chọn 1: in menu phụ, 1 in to_text và tổng, 2 hỏi vị trí rồi gọi page và in từng dòng 
    - Lựa chọn 2: hỏi mã, gọi deposit
    - Lựa chọn 3: hỏi mã và vị trí, gọi prioritize
    - Lựa chọn 4: hỏi vị trí, gọi cancel_at
    - Lựa chọn 5: dừng. Lựa chọn khác: in thông báo menu sai rồi hỏi lại
- Các loại lỗi dữ liệu trong vòng lặp và in "Lỗi: <thông báo>"
- Hàm nghiệp vụ nhận vị trí từ 1, đổi thành chỉ số từ 0 (vị trí trừ 1) trước khi gọi insert_at, remove_at
## 3. Sơ đồ con trỏ khi chèn, hủy
```
Chèn vị trí 1: head -> [MỚI] -> [KH101] -> ... -> [KH105] -> None (tail)
    new_node.next = head, đổi head = new_node
    Nếu danh sách ban đầu rỗng thì đổi cả tail = new_node, ngược lại tail giữ nguyên

Chèn vào giữa: ... -> [previous] -> [MỚI] -> [previous.next cũ] -> ...
    new_node.next = previous.next, rồi previous.next = new_node
    Không đổi head lẫn tail

Chèn vị trí n + 1: head -> ... -> [KH105] -> [MỚI] -> None (tail mới)
    previous.next = new_node (node cuối cũ đổi next), đổi tail = new_node; head giữ nguyên

Hủy vị trí n: head -> ... -> [KH104] -> None (tail mới)
    previous.next = None, đổi tail = previous
```


## 4. Số node đi qua và Big-O

| Phương thức | Số node đi qua (vị trí k) | Big-O |
|---|---|---|
| get | k node (đi k - 1 bước tới node thứ k) | O(n) |
| insert_at | k - 1 node để tới node đứng trước vị trí chèn (vị trí 1: 0 node; vị trí n + 1: n node) | O(n)|
| remove_at | k - 1 node để tới node đứng trước (vị trí 1: 0 node) | O(n) |
| page | n node để count() lấy giới hạn, rồi k - 1 node tới vị trí bắt đầu, rồi tối đa 3 node để đọc | O(n) |

## 5. So với list Python
- Chèn ở vị trí 1 với list Python: phải dịch toàn bộ n phần tử sang phải một ô, tốn O(n) lần gán
- Chèn ở vị trí 1 với danh sách liên kết: không dịch phần tử nào, chỉ 2 phép gán (N.next = head, head = N), tốn O(1)
