# Phân tích và thiết kế: Thẻ thành viên Highlands

## 1. Input / Output của từng chức năng

Lịch sử ban đầu là danh sách các hóa đơn:

- 45.000 đồng
- 120.000 đồng
- 59.000 đồng
- 35.000 đồng
- 210.000 đồng
- 65.000 đồng

Mỗi hóa đơn được tính số điểm bằng phép chia nguyên cho 10.000.

| Chức năng | Input | Output khi xử lý bình thường | Output trong trường hợp lỗi |
|---|---|---|---|
| 1. Xem lịch sử và điểm | Không cần | Mỗi dòng có số thứ tự và số tiền, sau đó in Điểm và Hạng | Lịch sử rỗng: Chưa có hóa đơn nào. |
| 2. Thêm hóa đơn | Chuỗi số tiền | Thêm hóa đơn vào cuối danh sách, rồi in Đã thêm hóa đơn <tiền>. Điểm mới: <p>. | Không phải số nguyên hoặc ngoài 1.000–5.000.000: Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000 |
| 3. Đếm hóa đơn lớn | Chuỗi ngưỡng | In Có <k> hóa đơn từ <ngưỡng> trở lên. Hóa đơn bằng ngưỡng cũng được tính. | Ngưỡng không phải số nguyên dương: Lỗi: Ngưỡng phải là số nguyên dương |
| 4. Hóa đơn lớn nhất | Không cần | In Hóa đơn lớn nhất: <tiền> | Lịch sử rỗng: Chưa có hóa đơn nào. |
| 5. Thoát | Không cần | In Cảm ơn quý khách. Hẹn gặp lại! và kết thúc chương trình | Lựa chọn không thuộc 1–5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

Ví dụ điểm và hạng:

- Tổng điểm dưới 50: Thành viên.
- Từ 50 điểm: Bạc.
- Từ 100 điểm: Vàng.
- Từ 200 điểm: Kim cương.

## 2. Luồng chương trình

### Chức năng 1: Xem lịch sử và điểm

1. Kiểm tra danh sách bills.
2. Nếu danh sách rỗng thì in Chưa có hóa đơn nào và kết thúc chức năng.
3. Duyệt danh sách bằng enumerate, bắt đầu số thứ tự từ 1.
4. Mỗi phần tử được định dạng bằng hàm money.
5. Gọi total_points(bills) để tính tổng điểm.
6. Gọi tier(points) để xác định hạng.
7. In kết quả theo dạng: Điểm: <p> - Hạng: <hạng>.

Mã giả:

    nếu bills rỗng:
        in "Chưa có hóa đơn nào."
        kết thúc

    với index, bill trong bills:
        in index + ". " + money(bill)

    points = total_points(bills)
    hạng = tier(points)
    in "Điểm: " + points + " - Hạng: " + hạng

### Chức năng 2: Thêm hóa đơn

1. Đọc chuỗi số tiền.
2. Gọi add_bill(bills, text).
3. Hàm add_bill loại bỏ khoảng trắng hai đầu.
4. Nếu chuỗi không hoàn toàn là chữ số thì ném ValueError.
5. Chuyển chuỗi sang số nguyên.
6. Nếu số tiền nhỏ hơn 1.000 hoặc lớn hơn 5.000.000 thì ném ValueError.
7. Nếu hợp lệ thì thêm số tiền vào cuối danh sách.
8. Tính lại điểm bằng total_points và in kết quả.

Mã giả:

    text = nhập chuỗi số tiền

    thử:
        amount = add_bill(bills, text)
        points = total_points(bills)
        in "Đã thêm hóa đơn " + money(amount) +
           ". Điểm mới: " + points + "."
    bắt ValueError:
        in "Lỗi: " + thông báo lỗi

Trong trường hợp lỗi, bills không được thay đổi.

### Chức năng 3: Đếm hóa đơn lớn

1. Đọc chuỗi ngưỡng.
2. Kiểm tra chuỗi có phải số nguyên dương hay không.
3. Nếu sai thì in thông báo lỗi.
4. Nếu hợp lệ thì gọi count_big(bills, threshold).
5. Định dạng ngưỡng bằng hàm money.
6. In kết quả theo yêu cầu.

Mã giả:

    text = nhập chuỗi ngưỡng

    nếu text không chứa toàn chữ số hoặc int(text) <= 0:
        in "Lỗi: Ngưỡng phải là số nguyên dương"
    ngược lại:
        threshold = int(text)
        count = count_big(bills, threshold)
        in "Có " + count + " hóa đơn từ " +
           money(threshold) + " trở lên."

### Chức năng 4: Hóa đơn lớn nhất

1. Gọi largest(bills).
2. Nếu kết quả là None thì in Chưa có hóa đơn nào.
3. Nếu không phải None thì định dạng số tiền bằng money và in kết quả.

Mã giả:

    amount = largest(bills)

    nếu amount là None:
        in "Chưa có hóa đơn nào."
    ngược lại:
        in "Hóa đơn lớn nhất: " + money(amount)

### Chức năng 5: Thoát

1. In Cảm ơn quý khách. Hẹn gặp lại!.
2. Trả khỏi hàm main để kết thúc vòng lặp.

Nếu lựa chọn không nằm trong 1–5 thì in:

    Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.

Sau đó hiển thị lại menu chính.

## 3. Phân tích ba hàm đệ quy

### 3.1 Hàm total_points

Trường hợp cơ sở:

- Nếu bills rỗng thì trả về 0.

Bước đệ quy:

- Tách phần tử đầu là first.
- Tách phần còn lại là rest.
- Điểm của first bằng first // 10000.
- Trả về điểm của first cộng kết quả của total_points(rest).

Chuỗi lời gọi với danh sách [45000, 120000, 59000]:

    total_points([45000, 120000, 59000])
    → 4 + total_points([120000, 59000])
    → 12 + total_points([59000])
    → 5 + total_points([])
    → 5 + 0
    → kết quả 21

Hàm chắc chắn dừng vì mỗi lần gọi truyền vào danh sách ngắn hơn đúng một phần tử. Cuối cùng danh sách rỗng thì đi vào trường hợp cơ sở.

### 3.2 Hàm count_big

Trường hợp cơ sở:

- Nếu bills rỗng thì trả về 0.

Bước đệ quy:

- Tách phần tử đầu là first.
- Tách phần còn lại là rest.
- Nếu first lớn hơn hoặc bằng threshold thì phần tử đầu đóng góp 1.
- Ngược lại phần tử đầu đóng góp 0.
- Cộng đóng góp này với kết quả đếm trên rest.

Hàm chắc chắn dừng vì list được rút gọn từng phần tử đầu cho đến khi rỗng.

Ví dụ count_big([45000, 120000, 59000, 210000], 60000) trả 2 vì hai hóa đơn 120.000 đồng và 210.000 đồng đạt ngưỡng.

### 3.3 Hàm largest

Trường hợp cơ sở:

- bills rỗng: trả về None.
- bills chỉ có một phần tử: trả về chính phần tử đó.

Bước đệ quy:

- Tách first là phần tử đầu.
- Gọi largest(rest) để tìm giá trị lớn nhất của phần còn lại.
- Nếu first lớn hơn hoặc bằng rest_largest thì trả về first.
- Ngược lại trả về rest_largest.

Hàm không dùng hàm max và không làm thay đổi danh sách bills.

Hàm chắc chắn dừng vì danh sách được rút ngắn sau mỗi lần gọi. Dù danh sách rỗng hoặc còn một phần tử đều là trường hợp cơ sở.

## 4. Tác động của đệ quy khi có 5.000 hóa đơn

Ba hàm đệ quy có thể cần khoảng 5.000 tầng gọi khi xử lý danh sách có 5.000 phần tử.

Python thường giới hạn độ sâu đệ quy khoảng 1.000 tầng. Vì vậy, ba hàm có thể gây RecursionError nếu chương trình thực hiện trực tiếp trên danh sách 5.000 hóa đơn.

Trong trường hợp 500 hóa đơn, độ sâu đệ quy nhỏ hơn giới hạn thông thường nên các hàm có thể chạy bình thường và hoàn thành trong thời gian ngắn.

Các hàm đệ quy không làm thay đổi lịch sử hóa đơn vì chúng chỉ đọc dữ liệu hoặc tạo danh sách con rest, không thêm, xóa hoặc gán giá trị vào bills ban đầu.
