# Probability Lab V8.4 — Tự mở đề

Giữ giao diện và nội dung V8.1. Website có hai tệp chạy chính: `index.html` và `questions.js`. Không có màn hình tải PDF trong giao diện. Bản cung cấp chưa chứa bản sao đề của ebook bên thứ ba.

## Cách A — GitHub/HTTPS
Đặt PDF gốc mà bạn có quyền sử dụng cạnh `index.html`, tên `source.pdf` hoặc tên `NBV-Ebook TỔ HỢP - XÁC SUẤT.pdf`. Trang tự đọc PDF và dựng vùng câu được chọn bằng PDF.js (cần Internet). Không cần chọn file trong web. PDF là tài nguyên tĩnh; repository riêng tư không đảm bảo GitHub Pages riêng tư.

## Cách B — Offline (kể cả mở index.html trực tiếp)
Đặt ebook gốc cùng thư mục; chạy một lần `python -m pip install pymupdf` và `python make_questions.py`. Công cụ tự xác định đúng PDF bằng SHA-256, cắt từng câu theo chỉ mục đã hiệu chỉnh, tạo một tệp `questions.js`. Sau đó chỉ cần giữ index.html và questions.js (kèm thông báo giấy phép MathJax). Không cần PDF, không cần chạy lại công cụ, không tải nguồn trong giao diện. Chỉ sử dụng hoặc phân phối dữ liệu đề khi có quyền.
