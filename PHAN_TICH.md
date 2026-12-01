# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | str | trả về dữ liệu int từ 0 đến 23| bỏ qua khoảng trắng, chuỗi sai định dạng, khung giờ hoặc phút hoặc rỗng trả vè none |
| `count_by_hour(times)` | list[str]| trả về (counts, invalid). counts là danh sách 24 số nguyên, mỗi ô đếm số đơn trong một giờ. invalid là số dòng lỗi | Dòng lỗi chỉ tăng invalid. Danh sách rỗng trả về 24 ô bằng 0 và invalid = 0. Nếu toàn dòng lỗi thì 24 ô vẫn bằng 0 và invalid bằng số dòng đầu vào|
| `peak_hour_message(times)` |list[str] | Một chuỗi str ghi khung giờ đông nhất, số đơn và số dòng lỗi đã bỏ qua |Nếu đồng hạng thì chọn giờ sớm hơn. Giờ một chữ số có số 0 ở đầu, như 08:00 - 08:59. Nếu danh sách rỗng hoặc toàn dòng lỗi, trả về Chưa có đơn hàng hợp lệ. Bỏ qua X dòng lỗi., với X là số dòng lỗi |        

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

| Giờ | Số đơn |
|---|---|
|09 | 1|
|13 | 2|
|20 | 3|
|21 | 2|


## 3. Các bước kiểm tra trong parse_hour
- dùng strip() để bỏ khoảng trắng ở hai đầu
- Kiểm tra chuỗi có đúng 5 ký tự và text[2] là dấu :
- Tách giờ và phút. Kiểm tra cả hai phần chỉ chứa chữ số 0–9
- Đổi sang int, rồi kiểm tra giờ từ 0 đến 23 và phút từ 0 đến 59
- Nếu hợp lệ thì trả về giờ. Nếu sai ở bất kỳ bước nào thì trả về None
## 4. Mã giả của peak_hour_message
Lấy counts và invalid từ count_by_hour(times)
Tìm số đơn lớn nhất trong counts
Nếu số lớn nhất bằng 0
Trả thông báo chưa có đơn hợp lệ, kèm số dòng lỗi
Tìm giờ đầu tiên có số đơn bằng số lớn nhất
Định dạng giờ bằng 2 chữ số
Trả thông báo gồm khung giờ, số đơn và số dòng lỗi
## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` |O(1) | O(1)|
| `count_by_hour` | O(n)| O(1)|
| `peak_hour_message` | O(n)| O(1)|

So với cách lưu tất cả các giờ rồi sắp xếp:
Cách lưu tất cả các giờ rồi sắp xếp bằng phép so sánh tốn O(n log n) thời gian trong trường hợp xấu nhất và O(n) bộ nhớ cho danh sách. Cách 24 ô đếm dùng O(n) thời gian và O(1) bộ nhớ phụ.
## 6. Thêm khung giờ vắng nhất
Dùng lại 24 ô đếm và tìm ô có số đơn nhỏ nhất nhưng lớn hơn 0. Nếu tất cả ô đều bằng 0 thì không có khung giờ vắng nhất. Nếu muốn dùng cùng quy tắc với giờ cao điểm, khi bằng nhau thì chọn giờ sớm hơn.
Bước này chỉ duyệt thêm 24 ô, nên độ phức tạp vẫn là O(n) thời gian và O(1) bộ nhớ phụ.