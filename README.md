# GameNote — Game Wiki & Guides

> Ứng dụng web Full-stack quản lý kiến thức, hướng dẫn và cộng đồng game. Đồ án tốt nghiệp ngành Công nghệ thông tin, tháng 11/2026.

**Tác giả:** Lê Quốc Hiệu · **Loại dự án:** Web application / Full-stack

![React](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white) ![Express](https://img.shields.io/badge/Express-5-20232a?logo=express&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17+-4169e1?logo=postgresql&logoColor=white)

## 🎬 Video Demo Dự Án

[▶️ **Xem video demo GameNote (60 giây)**](./GameNote_Review_Le_Quoc_Hieu.mp4)

Video giới thiệu giao diện chạy thực tế: danh mục và tìm kiếm game, bài hướng dẫn, chat tra cứu kiến thức nội bộ, dashboard và quản lý bài viết. Video sử dụng dữ liệu demo và phụ đề tiếng Việt.

## Giới thiệu

GameNote tập trung thông tin game, bài hướng dẫn, wiki và sự kiện vào một nền tảng có thể tìm kiếm. Hệ thống hỗ trợ cộng đồng đóng góp nội dung và quy trình kiểm duyệt, đồng thời phân tách rõ giao diện, API và cơ sở dữ liệu.

## Chức năng chính

| Vai trò | Chức năng |
| --- | --- |
| Khách | Duyệt game, tìm kiếm, đọc bài viết và wiki, tra cứu sự kiện |
| Thành viên | Đăng ký, đăng nhập, bình luận, lưu bài viết, đánh giá game, quản lý tài khoản |
| Biên tập viên | Soạn bài, lưu bản nháp, gửi duyệt nội dung |
| Quản trị viên | Duyệt bài, quản lý game, người dùng, sự kiện, nội dung, khôi phục từ thùng rác |

- Chat tra cứu kiến thức từ dữ liệu nội bộ của website.
- Khôi phục mật khẩu bằng OTP email, có giới hạn thời gian và số lần thử.
- REST API, kiểm tra dữ liệu đầu vào và kiểm soát quyền ở phía máy chủ.

## Công nghệ sử dụng

| Thành phần | Công nghệ |
| --- | --- |
| Frontend | React 19, TypeScript, React Router 7, Vite 6 |
| Backend | Node.js 22+, Express 5, TypeScript, Zod |
| Database | PostgreSQL 17+, SQL, migrations |
| Authentication | bcryptjs, JWT, HttpOnly cookie, quản lý phiên |
| Testing | Node.js test runner, Supertest |

## Kiến trúc hệ thống

~~~mermaid
flowchart LR
  U[Người dùng] --> F[React / TypeScript]
  F -->|REST API| B[Express / Node.js]
  B -->|SQL| D[(PostgreSQL)]
  B -->|OTP| E[SMTP hoặc Resend]
~~~

## Tải mã nguồn

[Tải gói mã nguồn GameNote (ZIP)](./gamenote-source-public.zip). Giải nén vào một thư mục mới, sau đó làm theo hướng dẫn cài đặt bên dưới. Bản này giữ mã nguồn frontend, backend, migration và các bài kiểm thử, không gồm dữ liệu tài khoản cũ hoặc media chưa xác minh quyền.

## Cấu trúc mã nguồn

- gamenote_frontend/ — trang người dùng, quản trị và tiện ích dùng chung.
- gamenote_backend/ — API, xác thực, migration, dữ liệu mẫu, script và test.

## Chạy dự án cục bộ

Yêu cầu Node.js 22+, npm và PostgreSQL 17+. Tạo database PostgreSQL **mới, rỗng**. Trong PowerShell, tại thư mục gốc dự án:

~~~powershell
cd gamenote_backend
npm ci
Copy-Item .env.example .env
~~~

Sửa DATABASE_URL trỏ đến database mới, APP_ORIGIN=http://localhost:5173, JWT_SECRET bằng chuỗi ngẫu nhiên ít nhất 32 ký tự. Chỉ dùng PASSWORD_RESET_DELIVERY=console để thử OTP tại máy cá nhân. Sau đó:

~~~powershell
npm run db:init
npm run dev
~~~

Lệnh db:init tạo dữ liệu mẫu và tài khoản demo ngẫu nhiên trong demo-accounts.txt. Không commit tệp này hoặc .env. API mặc định: http://localhost:3001/api/health.

Mở terminal khác tại thư mục gốc:

~~~powershell
cd gamenote_frontend
npm ci
Copy-Item .env.example .env
npm run dev
~~~

Truy cập http://localhost:5173. Tính năng email thật cần cấu hình SMTP hoặc Resend.

## Kiểm thử và giới hạn

Chạy npm run typecheck, npm run build và npm test riêng tại mỗi thư mục frontend/backend. Backend integration test cần DATABASE_URL và quyền tạo schema tạm. Tài liệu đồ án ghi nhận một bản tích hợp từng có 78 test đạt; bản portfolio này chưa chạy lại toàn bộ kiểm thử và chưa xác nhận triển khai production.

Dữ liệu tài khoản cũ, mật khẩu demo, khóa API và media chưa xác minh quyền phân phối được giữ ngoài repository công khai. Một số hình minh họa có thể không hiển thị trong bản portfolio.

## Hướng phát triển

- Bổ sung kiểm thử end-to-end và CI.
- Tối ưu tìm kiếm, trải nghiệm mobile và khả năng truy cập.
- Hoàn thiện quy trình triển khai, sao lưu và giám sát hệ thống.

---

GameNote là đồ án học thuật. Tên và nhãn hiệu game thuộc các chủ sở hữu tương ứng.
