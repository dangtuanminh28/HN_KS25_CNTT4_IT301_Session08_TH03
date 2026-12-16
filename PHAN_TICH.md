# Phân tích và thiết kế: đặt cọc CellphoneS

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | choice_mini(str) <br> Menu phụ: Chức năng 2: vị trí(int) | Menu phụ: <br> - Chức năng 1: In ra vị trí từ đầu đến cuối và tổng số khách <br> - Chức năng 2: In 3 khách từ vị trí người dùng nhập | Nhập sai menu phụ: "Lựa chọn không hợp lệ." <br> Danh sách rỗng: "Lỗi: Danh sách đặt cọc đang trống". Vị trí không phải số nguyên: "Lỗi: Vị trí phải là số nguyên". Vị trí không hợp lệ: "Lỗi: Vị trí phải từ 1 đến (n)"|
| 2 | mã(str) | | Danh sách trống: "Danh sách đặt cọc đang trống" <br> Vị trí âm: "Vị trí phải là số nguyên" <br> Vị trí ngoài: "Vị trí phải từ 1 đến <largest>"|
| 3 | | | |
| 4 | vị trí(int) | In ra: " (mã, vị trí)"| Danh sách trống: "Danh sách đặt cọc đang trống" <br> Vị trí âm: "Vị trí phải là số nguyên" <br> Vị trí ngoài: "Vị trí phải từ 1 đến <largest>"|
| 5 | Không có | In ra: ""| Nhập sai chức năng: "Vui lòng nhập (1-5)!"|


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

## 4. Số node đi qua và Big-O

| Phương thức | Số node đi qua (vị trí k) | Big-O |
|---|---|---|
| | | |

## 5. So với list Python
