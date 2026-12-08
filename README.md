# Lantro ERP — theo dõi bug

Website tĩnh một file (`index.html`), chạy trên GitHub Pages:
https://quangthaiwin.github.io/lantro-bug-tracker/

Dữ liệu (report, phản hồi các bên, mức độ / tình trạng) lưu ở Supabase. Key trong `index.html` là key công khai; mọi thao tác ghi đều được CSDL kiểm tra mã đăng nhập của từng bên.

Cập nhật website: sửa `index.html`, rồi `git commit` và `git push` lên `main`. GitHub Pages tự triển khai sau 1–2 phút.
