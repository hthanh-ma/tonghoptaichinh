# Tổng hợp tài chính

Web theo dõi đơn hàng, công nợ, kho, chi phí và xuất Excel cho kế toán. Toàn bộ web nằm trong một file `index.html`. Dữ liệu được lưu trực tuyến vào Google Sheet của bạn qua `Code.gs` (Google Apps Script).

## Bước 1 — Đưa web lên GitHub Pages

1. Tạo repository mới trên GitHub (ví dụ `tong-hop-tai-chinh`).
2. Upload `index.html`, `README.md`, `.nojekyll`, `.gitignore` vào nhánh `main`. **Không** cần upload `Code.gs` (nếu upload cũng không sao vì mã bí mật không nằm trong file này cho tới khi bạn sửa nó — đừng commit bản đã điền mã bí mật).
3. **Settings → Pages** → *Deploy from a branch* → nhánh `main`, thư mục `/ (root)` → **Save**.
4. Sau 1–2 phút web chạy tại `https://<tên-tài-khoản>.github.io/tong-hop-tai-chinh/`.

## Bước 2 — Tạo nơi lưu dữ liệu trên Google Sheet

1. Tạo một Google Sheet mới (ví dụ "Tổng hợp tài chính – dữ liệu").
2. Trong Sheet: **Tiện ích mở rộng → Apps Script**. Xoá code mẫu, dán toàn bộ nội dung `Code.gs`.
3. Đổi dòng `const MA_BI_MAT = '...'` thành một chuỗi khó đoán (≥ 16 ký tự). Bấm Lưu.
4. **Triển khai → Tùy chọn triển khai mới** → bánh răng → **Ứng dụng web**:
   - Thực thi dưới dạng: **Tôi**
   - Người có quyền truy cập: **Bất kỳ ai**
   → **Triển khai** → cấp quyền bằng tài khoản Google của bạn (nếu hiện "Google chưa xác minh ứng dụng này", chọn *Nâng cao → Đi tới … (không an toàn)* — đây là script của chính bạn).
5. Copy **URL ứng dụng web** (kết thúc bằng `/exec`).

## Bước 3 — Kết nối

Mở web → **Dữ liệu** → mục *Lưu trực tuyến bằng Google Sheet* → dán URL và mã bí mật → **Kết nối**.
Ở máy khác: mở cùng link GitHub Pages, nhập cùng URL và mã bí mật.

## Cách hoạt động

- Mỗi thay đổi tự lưu lên Sheet sau 1–2 giây. Góc trên bên phải hiện trạng thái "Đã lưu Google Sheet · giờ".
- Mất mạng: dữ liệu vẫn giữ trong trình duyệt và tự thử lưu lại.
- Mở web ở máy khác hoặc quay lại tab: tự tải bản mới nhất.
- Nếu hai máy cùng sửa khi một máy đang mất mạng, web sẽ hỏi dùng bản nào.
- Sheet `_data` (ẩn) chứa dữ liệu gốc — **không sửa tay**. Các sheet Đơn hàng, Công nợ, Chi phí… chỉ để xem/lọc; sửa ở đó sẽ bị ghi đè ở lần lưu sau.
- Sửa code Apps Script: **Quản lý triển khai → Chỉnh sửa → Phiên bản mới** để giữ nguyên URL.

## Bảo mật

- Giữ URL và mã bí mật cho riêng bạn. Không có mã bí mật thì không đọc/ghi được dữ liệu.
- Không commit file sao lưu `.json` hay `Code.gs` đã điền mã bí mật lên repository công khai.
