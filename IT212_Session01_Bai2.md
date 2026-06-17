# BÀI 2: Tối ưu Prompt (Giải nghĩa logic code Java)

### 1. Nội dung Prompt sau khi tối ưu
"Hãy giải thích ngắn gọn logic rẽ nhánh của hàm Java này, đặc biệt làm rõ điều kiện để đạt hạng 'VIP' và các trường hợp trả về kết quả 'Standard'."

### 2. Minh chứng thực nghiệm với AI

```text
Prompt: Hãy giải thích ngắn gọn logic rẽ nhánh của hàm Java này, đặc biệt làm rõ điều kiện để đạt hạng 'VIP' và các trường hợp trả về kết quả 'Standard'.

Phản hồi của AI:
Hàm `checkLevel(int points)` hoạt động dựa trên cơ chế rẽ nhánh (if - implicit else) như sau:

- Điều kiện đạt hạng 'VIP': Nếu tham số `points` có giá trị từ 1000 trở lên (points >= 1000), hàm sẽ thực thi lệnh return "VIP" và kết thúc ngay lập tức.
- Trường hợp trả về 'Standard': Nếu điều kiện trên không được thỏa mãn (tức là `points` < 1000), chương trình sẽ bỏ qua khối `if` và thực hiện lệnh `return "Standard"` ở dòng tiếp theo.

Tóm tắt luồng thực thi:
1. Kiểm tra điều kiện `points >= 1000`.
2. Nếu đúng -> trả về "VIP" và thoát hàm.
3. Nếu sai -> tiếp tục thực thi và trả về "Standard".

Đây là cách viết code tối ưu bằng việc tận dụng cơ chế thoát sớm (early return), giúp mã nguồn ngắn gọn mà không cần sử dụng từ khóa `else`.