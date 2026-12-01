# Lớp Học Số

Website giao và nộp bài tập dành cho giáo viên, học sinh. Giao diện React + Vite, Supabase Auth/Postgres/Storage.

## Chạy thử
```bash
npm install
npm run dev
```

## Cấu hình dữ liệu và đăng nhập thật
1. Tạo dự án Supabase miễn phí, chạy toàn bộ SQL trong `supabase/schema.sql`.
2. Bật Google provider trong Supabase Auth và cấu hình OAuth Client ID/Secret ở Google Cloud. Thêm URL website vào Redirect URLs.
3. Sao chép `.env.example` thành `.env`, điền URL và anon key.
4. Giáo viên phải được cấp role `teacher` trong bảng `profiles` bởi quản trị viên. Không lưu mật khẩu vai trò trong mã frontend.
5. Tạo bucket Storage tên `submissions` (private) và áp dụng chính sách trong schema.

Khi chưa có cấu hình Supabase, ứng dụng hiển thị chế độ xem thử; dữ liệu chưa được đồng bộ giữa các thiết bị. Đăng nhập Google, phân quyền và tải tệp thật chỉ hoạt động sau khi cấu hình Supabase.

## Triển khai miễn phí
Có thể kết nối repository với Cloudflare Pages: Build command `npm run build`, output directory `dist`; thêm hai biến môi trường Supabase ở mục Settings > Environment variables.
