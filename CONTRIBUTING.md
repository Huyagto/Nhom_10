# Hướng dẫn đóng góp

## Quy ước commit

Dùng Conventional Commits, mô tả ngắn gọn thay đổi bằng tiếng Anh và chia commit theo mục đích:

```text
<type>(<scope>): <summary>
```

Ví dụ: `feat: add input validation`, `fix: handle empty file`, `docs: clarify build steps`, `refactor: simplify parsing`, `chore: organize project files`.

Các type thường dùng: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `style`, `perf`, `build`, `ci`. Scope có thể bỏ nếu không cần. Dùng động từ chủ động; tránh message chung chung như `update`, `fix bug` hoặc `final`.

## Nhánh và pull request

- Tạo nhánh từ `main`: `feat/<ten-ngan>`, `fix/<ten-ngan>`, `docs/<ten-ngan>` hoặc `chore/<ten-ngan>`.
- Mỗi pull request tập trung vào một thay đổi, nêu mục tiêu và cách kiểm tra.
- Giữ mã nguồn, tài liệu và bài nộp trong các thư mục có mục đích rõ ràng; không đổi tên hoặc xóa tài liệu/bài nộp khi chưa xác nhận các tham chiếu liên quan.
- Không commit secrets, dữ liệu cá nhân hoặc file build tạm.

## Kiểm tra

Biên dịch hoặc chạy thử phần bị thay đổi trước khi gửi; ghi rõ môi trường và kết quả.