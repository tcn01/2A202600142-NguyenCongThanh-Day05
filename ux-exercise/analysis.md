Đề 3: AI chấm bài luận

Case tham chiếu

AI chấm bài luận tiếng Việt → chấm sai / thiếu công bằng → học sinh khiếu nại → ảnh hưởng uy tín hệ thống
AI sai ≠ bug nhỏ → ảnh hưởng trực tiếp đến đánh giá con người

| Khi nào xảy ra (Trigger)                     | Chuyện gì xảy ra (Hậu quả)              | Xử lý thế nào (Mitigation)             |
| -------------------------------------------- | --------------------------------------- | -------------------------------------- |
| Đề mở                                        | AI hiểu lệch ý → chấm thấp bài sáng tạo | Cho phép nhiều rubric, không chấm cứng |
| Học sinh dùng từ địa phương                  | AI không hiểu → chấm sai                | Chuẩn hóa + dictionary mở rộng         |
| Bài quá dài                                  | AI bỏ sót ý → chấm thiếu                | Chunk + xử lý từng đoạn                |
| Bài quá ngắn nhưng đúng ý                    | AI chấm thấp vì “thiếu độ dài”          | Không phụ thuộc độ dài tuyệt đối       |
| Prompt injection (HS cố tình “lừa” AI)       | AI bị dẫn dắt cho điểm cao              | Filter nội dung đầu vào                |
| Copy từ mạng                                 | AI không phát hiện → chấm cao           | Tích hợp plagiarism check              |
| Dữ liệu train lệch (bias)                    | AI ưu ái một kiểu viết                  | Audit dataset                          |
| Không hiểu ngữ cảnh câu hỏi                  | Chấm sai tiêu chí                       | Parse đề rõ ràng trước khi chấm        |
| Học sinh hỏi lại AI (“tại sao điểm thấp?”)   | AI giải thích sai hoặc không nhất quán  | Lưu reasoning + explainable AI         |
