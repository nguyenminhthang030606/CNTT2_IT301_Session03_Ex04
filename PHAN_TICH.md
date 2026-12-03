# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

| Tầng | balance | Gọi tiếp | Giá trị trả về |
|---|---|---|---|
| 1 | 1.000.000 | months_to_goal(1800000, 5000000, 800000) | Không hoàn thành |
| 2 | 1.800.000 | months_to_goal(2600000, 5000000, 800000) | Không hoàn thành |
| 3 | 2.600.000 | months_to_goal(3400000, 5000000, 800000) | Không hoàn thành |
| 4 | 3.400.000 | months_to_goal(4200000, 5000000, 800000) | Lỗi TypeError khi tính None + 1 |
| 5 | 4.200.000 | months_to_goal(5000000, 5000000, 800000) | None |
| 6 | 5.000.000 | Không gọi tiếp | 0 |

Tầng trả về None và lý do vì sao lỗi là TypeError:
Tầng 5 trả về None vì dòng đệ quy months_to_goal(balance + monthly, goal, monthly) + 1 thiếu từ khóa return nên Python mặc định trả về None
Khi giá trị None từ tầng 5 trả ngược lên tầng 4, tầng 4 thực hiện phép cộng None + 1
Vì không thể cộng kiểu NoneType với kiểu int nên Python báo lỗi TypeError

## 2. Điều kiện balance == goal và cơ sở đúng

Với số dư 0đ, mục tiêu 1.000.000đ, góp 300.000đ mỗi tháng, giá trị balance lần lượt là 0, 300.000, 600.000, 900.000, 1.200.000, 1.500.000
Điều kiện balance == goal không bao giờ đúng vì số dư nhảy vượt qua mốc 1.000.000
Hàm sẽ gọi đệ quy vô hạn cho đến khi tràn call stack và báo lỗi RecursionError
Cách sửa điều kiện cơ sở là đổi if balance == goal: thành if balance >= goal:

## 3. Góp 0đ: kiểm tra cần thêm

Với mức góp 0đ hoặc số âm, giá trị balance + monthly không tăng lên nên lời gọi đệ quy không tiến về điều kiện cơ sở và gây lỗi RecursionError
Kiểm tra cần thêm là if monthly <= 0: return None
Đặt kiểm tra này ngay sau điều kiện cơ sở if balance >= goal: return 0

## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError

Với số dư 0đ, mục tiêu 100.000.000đ, góp 50.000đ mỗi tháng, cần 2.000 tháng, tương ứng với 2.001 tầng đệ quy
Giới hạn độ sâu call stack mặc định của Python là khoảng 1.000 tầng
Số tầng thực tế là 2.001 vượt quá giới hạn này nên chương trình vẫn báo lỗi RecursionError

## 5. Cách vòng lặp; so sánh bộ nhớ phụ

def months_to_goal(balance, goal, monthly):
    if balance >= goal:
        return 0
    if monthly <= 0:
        return None
    months = 0
    while balance < goal:
        balance += monthly
        months += 1
    return months

| Cách | Bộ nhớ phụ |
|---|---|
| Đệ quy | O(n) vì phải lưu n khung trên call stack |
| Vòng lặp | O(1) vì chỉ dùng cố định các biến balance và months |

## 6. Vì sao không dùng sys.setrecursionlimit(100000)

Không giải quyết triệt để vì nếu mục tiêu cần nhiều hơn 100.000 tháng thì chương trình vẫn gặp RecursionError
Tốn nhiều bộ nhớ RAM vì mỗi tầng đệ quy đều chiếm một khung trên call stack
Gây nguy cơ sập chương trình đột ngột nếu vượt quá dung lượng stack của hệ điều hành