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

## Xuất bản trên Cloudflare Pages (miễn phí)
1. Đăng nhập Cloudflare và mở Workers & Pages > Create > Pages > Connect to Git.
2. Chọn repository `dohue0605/lop-hoc-so`, production branch `main`.
3. Framework preset: Vite; Build command: `npm run build`; Build output directory: `dist`.
4. Thêm biến `VITE_SUPABASE_URL` và `VITE_SUPABASE_ANON_KEY` trong Settings > Environment variables (Production và Preview).
5. Nhấn Save and Deploy. Cloudflare sẽ cung cấp địa chỉ `*.pages.dev`; thêm địa chỉ đó vào Supabase Auth > URL Configuration > Site URL và Redirect URLs.
6. Trong Google Cloud Console, thêm callback URL do Supabase cung cấp vào OAuth Authorized redirect URIs.

## Phạm vi bản mã hiện tại
Đây là bản khởi tạo giao diện responsive và một số luồng tương tác xem thử. Khi chưa có dự án Supabase và cấu hình OAuth/Cloudflare của chủ tài khoản, không thể xác thực Google, đồng bộ dữ liệu thật hoặc phát hành một URL công khai. Một số thao tác trên giao diện hiện lưu cục bộ để xem thử; cần hoàn thiện kết nối CRUD và nộp tệp với Supabase trước khi dùng chính thức cho lớp học. Không đưa khóa service-role hoặc mật khẩu bí mật vào mã frontend.
