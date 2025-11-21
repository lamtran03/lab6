1. Trả lời câu hỏi
Mô hình dự đoán đúng từ "capital".

BERT được pretrain bằng Masked Language Modeling và BERT nhìn cả bên trái và phải của từ bị che nên hiệu quả cho tác vụ này.

Kết quả hợp lý với promt được đưa ra.

Mô hình phù hợp vì
- Được train để dự đoán từ tiếp theo.
- Chỉ nhìn chiều trái → phải như cách viết tự nhiên.
- Tối ưu cho sinh chuỗi dài, mượt và có ngữ cảnh.

Kích thước của vector: torch.Size([1, 768]). Tương ứng với hidden size của mô hình BERT.

Attention mask giúp Mean Pooling chỉ tính trung bình trên những token có nội dung thật, tránh ảnh hưởng của padding. Nếu không có, padding sẽ được tính vào trung bình và làm vector câu bị nhiễu và sai.

2. Giải thích code 
- Đã được giải thích trong comment code.

3. Hướng dẫn chạy 
- Chạy file ipynb .

4. Đánh giá kết quả
- Mô hình dự đoán đúng từ với độ tin cấy cao : 0.93.
- Dự đoán hợp lý với promt được đưa ra tạo câu văn mạch lạc.
- Tính toán vector biểu diễn câu hiệu quả.

4. Khó khăn và giải pháp 
- Sai cú pháp token [MASK] => Sửa thành <mask>.

5. Tài liệu tham khảo
- Tài liệu môn học lab6.
- https://web.stanford.edu/class/archive/cs/cs224n/cs224n.1244/final-projects/AnicetDushimeWaMungu.pdf