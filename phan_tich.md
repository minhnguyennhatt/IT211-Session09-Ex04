# Phân tích: Sự khác biệt cấu hình Log giữa Dev và Prod

## 1. Môi trường Dev

- Mục đích chính của môi trường Dev là hỗ trợ lập trình viên debug và kiểm tra lỗi nhanh trong quá trình phát triển.
- Log nên được in trực tiếp ra Console để dev dễ quan sát khi chạy ứng dụng trong IDE hoặc terminal.
- Mức log phù hợp là DEBUG vì dev cần xem nhiều thông tin chi tiết hơn, bao gồm luồng xử lý, dữ liệu đầu vào và các bước kiểm tra logic.
- Không nhất thiết phải lưu log ra file lâu dài vì môi trường Dev chủ yếu dùng để kiểm thử tạm thời.

## 2. Môi trường Prod

- Mục đích chính của môi trường Prod là vận hành ổn định, theo dõi lỗi và lưu lại lịch sử hoạt động của hệ thống.
- Log cần được ghi ra file `app.log` để sau khi ứng dụng tắt, restart hoặc server gặp sự cố vẫn có thể truy vết lỗi.
- Mức log phù hợp là INFO để ghi nhận các sự kiện quan trọng, đồng thời tránh ghi quá nhiều log DEBUG gây nặng hệ thống.
- Cần dùng cơ chế Rolling File để tự động cắt file log khi vượt quá dung lượng 10MB.
- Cần giữ log tối đa 30 ngày để phục vụ điều tra lỗi, đồng thời tránh làm đầy ổ cứng server.