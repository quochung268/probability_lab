# Kiểm thử V8.4
- Dữ liệu 327 câu, lời giải và lý thuyết trong JSON giống hệt V8.1.
- SHA-256 PDF gốc trùng chỉ mục; 361 vùng cắt.
- node --check: tất cả script nội tuyến đạt; Python compile đạt.
- Chromium 390 px với gói ảnh thử nghiệm (không phải đề ebook) được đưa vào HTML trong lúc thử: tự nhận 327 mục, dựng 361 vùng, ảnh đầu tải thành công, thanh nạp nguồn ẩn, không có pageerror.
- Điều hướng URL bị môi trường chặn, chưa kiểm thử tải questions.js từ đường dẫn thật hoặc PDF.js trên GitHub; chưa kiểm thử quá trình tạo ảnh thật trong lượt sửa này.
