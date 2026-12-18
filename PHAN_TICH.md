# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

Với [75, 99, 99, 129, 149], vòng lặp cũ chạy k từ 0 đến 4. Các cặp lần lượt là (75,99), (99,99), (99,129), (129,149). Tại k = 4, chương trình truy cập prices[5] nên bị IndexError. Nếu sửa phạm vi thành len(prices)-1 thì chỉ còn 4 cặp hợp lệ.

## 2. Lỗi với giá bằng nhau

Nếu chỉ sửa phạm vi, điều kiện >= vẫn coi (99,99) là cặp sai thứ tự. Khi đó bad = 1 và list đã xếp bị gợi ý Insertion sort. Cần dùng dấu > vì giá bằng nhau không phải cặp lệch.

## 3. Lỗi với list một phần tử

Với [120], bad = 0 và len(prices)-1 = 0. Nếu kiểm tra bad == len(prices)-1 trước thì điều kiện đúng và trả về "Xếp ngược". Đưa nhánh bad == 0 lên trước sẽ xử lý đúng cả list rỗng và một phần tử, không cần thêm trường hợp riêng.

## 4. Danh sách lỗi và dữ liệu làm lộ

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| Vượt chỉ số | range(len(prices)) và prices[k+1] | List có một phần tử hoặc dài hơn |
| Tính giá bằng nhau là lệch | >= | [5, 5] |
| Thứ tự nhánh sai | Kiểm tra bad == len-1 trước bad == 0 | [] hoặc [120] |

## 5. List xếp ngược

List xếp ngược có n-1 cặp kề nhau lệch. Có thể đảo list một lần thay vì chạy Bubble sort. Với n = 1.000, Bubble sort cần 999 + 998 + ... + 1 = 499.500 phép so sánh.

## 6. Chi phí đo trước

count_out_of_order cần n-1 phép so sánh, độ phức tạp O(n). Insertion sort trên list gần xếp xong thường cũng khoảng O(n), nên việc đo trước không phải lúc nào cũng tiết kiệm; nó có thể hữu ích nếu nhờ đó chọn được cách xử lý phù hợp.

## 7. Một cặp lệch mà vẫn tốn nhiều

Ví dụ [2, 3, 4, 5, 6, 1] chỉ có một cặp kề nhau lệch (6,1). Insertion sort vẫn phải so sánh 6,5,4,3,2 với 1, 4 lượt chèn đầu có 4 phép so sánh (mỗi lượt một lần); lượt cuối so sánh với 6, 5, 4, 3, 2 là 5 lần. Tổng cộng 9 phép so sánh.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| [] | 0, Đã xếp | 0, Đã xếp |
| [120] | 0, Đã xếp | 0, Đã xếp |
| [5, 5] | 0, Đã xếp | 0, Đã xếp |
| [20, 10] | 1, Xếp ngược | 1, Xếp ngược |
| [75, 99, 99, 129, 149] | 0, Đã xếp | 0, Đã xếp |
| [259, 99, 389, 149, 459, 129] | 3, Xáo trộn | 3, Xáo trộn |
