# LYDINC — Quy chuẩn giao diện và trải nghiệm

Bộ quy chuẩn UI dùng chung cho toàn hệ thống chuyển đổi số LYDINC.

## Nội dung

17 phần: nền tảng thiết kế, bảng màu HEX/RGB, typography, bố cục, thành phần UI, biểu mẫu, điều hướng, bảng dữ liệu, phản hồi, biểu đồ, bản đồ minh họa, hình ảnh, icon, kiến trúc thành phần, dashboard, mã tham khảo và checklist bàn giao.

`index.html` là trang độc lập với toàn bộ CSS, JavaScript, hình ảnh và font được nhúng sẵn. Có Montserrat và Be Vietnam Pro, giao diện sáng/tối, bố cục responsive và chế độ in. Giấy phép font được nhúng trong phần `font-licenses` của HTML.

Phông mặc định: **Be Vietnam Pro**. **Montserrat** là lựa chọn thứ hai và **Josefin Sans** là lựa chọn thứ ba trong menu phông toàn trang và mẫu typography. Các font và giấy phép được nhúng sẵn để sử dụng offline. Token tải xuống sử dụng cùng quy chuẩn này.

Dữ liệu và bản đồ dùng để minh họa UI. Các tương tác chạy trong trình duyệt, chưa kết nối dịch vụ nghiệp vụ.

### Bảng biểu nhập liệu

Trong mục **08 — Bảng dữ liệu & bộ lọc**, mẫu **Chỉnh sửa trực tiếp trong bảng** (`#editable-table`) có bộ lọc chương trình/cốt lõi, tìm kiếm, thêm và xóa dòng, hoàn tác, kiểm tra mã trùng/trường bắt buộc/khoảng số, lưu bản nháp bằng localStorage và xuất CSV theo bộ lọc. Bản nháp chỉ tồn tại trên trình duyệt đang sử dụng; chưa có API lưu dữ liệu nghiệp vụ.

Quy cách: chữ 16/24px, ô nhập cao 44px, padding ô 8px, tiêu đề cột bám trên, bảng rộng tối thiểu 1080px và cuộn ngang trong vùng riêng trên màn hình nhỏ. Thông số và hướng dẫn được trình bày ngay dưới mẫu.

### Nút nhận diện navy và gold

Trong mục **05 — Nút, nhãn & điều khiển**, nhóm `#brand-buttons` bổ sung nút navy/chữ trắng/đường nhấn vàng, biến thể gold và outline, các cỡ 44/56px và trạng thái hover/active/focus/disabled. Có mẫu đầu khối navy với đường vàng 3px, ví dụ thanh tác vụ, mã HTML/CSS để sao chép và tệp CSS tải trực tiếp.

### Cấu trúc phối màu theo từng vùng

Trong mục **04 — Khung & khoảng cách**, nhóm `#layout-recipes` có hai mẫu phối màu hoàn chỉnh: **A — Màn hình nghiệp vụ** và **B — Trang giới thiệu/cổng thông tin**. Mỗi mẫu có bảng màu nền/chữ/viền/điểm nhấn, cỡ chữ và khoảng cách cho từng vùng; ô HEX để sao chép; mã HTML và CSS dùng lại. Các mẫu phối màu giữ bảng màu sáng/tối riêng cố định để đối chiếu thông số chính xác khi đổi theme tài liệu. Ảnh vector trong mẫu chỉ minh họa bố cục.

### Footer dùng chung

Mẫu `#footer-pattern` trong mục **04** và footer cuối trang dùng bố cục theo ảnh: **LYDINC MAKER INNOVATION SPACE** và địa chỉ bên trái, **CONTACT US**, email/điện thoại và biểu tượng Zalo/Facebook/vị trí bên phải. Hàng trợ lý giáo dục STEAM LYDINC và bản quyền căn phải dưới đường phân cách. Footer giữ nền trắng, chữ tiêu đề 18/28px và nội dung 16/26px; mobile chuyển một cột. Có mã HTML/CSS sao chép và tải CSS. Email/điện thoại hoạt động; ba nút xã hội/vị trí hiển thị thông báo chưa cấu hình URL, cần gắn đường dẫn chính thức khi triển khai.

## Xem trên máy

Mở `index.html` bằng Chrome hoặc Edge. Có thể chạy một máy chủ tĩnh, ví dụ `python -m http.server 8000`, rồi mở http://localhost:8000.

## Deploy lên Vercel

1. Trong Vercel chọn **Add New → Project**.
2. Import repository **Thanhtuyentr19/lydinc_design**.
3. Chọn nhánh **main**, Root Directory là thư mục gốc của repository.
4. Framework Preset: **Other**. Cấu hình `vercel.json` đã đặt bỏ qua build và phục vụ thư mục gốc.
5. Chọn **Deploy**, sau đó chia sẻ địa chỉ deployment do Vercel cung cấp.

Không cần cài dependency hoặc biến môi trường. Nếu muốn mọi người xem mà không đăng nhập, kiểm tra Deployment Protection của dự án và quyền truy cập deployment production.

Tham khảo cấu hình: https://vercel.com/docs/project-configuration/vercel-json

## Cập nhật

Chỉnh sửa `index.html`, commit và push lên `main`. Khi repository đã kết nối với Vercel, các lần push tiếp theo sẽ được triển khai theo thiết lập Git của dự án.

## Cỡ chữ dễ đọc trên toàn trang

Nội dung nền 18px; menu, nút, nhãn, bảng, ô nhập, chú thích và footer chủ yếu 16px; mã mẫu và nhãn nhỏ tối thiểu 14px. Thang chữ: Display 52/62px, H1 34/44px, H2 28/36px, H3 24/32px, Body 18/28px, Label và Caption 16/24px. Mẫu typography và token JSON đã đồng bộ. Bố cục được kiểm tra từ 320 đến 1920px.

### Màu thanh tiến độ

Thanh tiến độ và thanh kéo dùng navy dịu `#405D85` qua token `--progress`, thay cho xanh tươi. Theme tối dùng `#8098BA` để giữ độ rõ trên nền tối. Token tải xuống là `--lyd-progress: #405D85`.

### Đồng bộ góp ý quy chuẩn từ Google Slides

Điểm nhấn dùng vàng tươi `#FACC15`, vàng nhũ `#EAB308`, nền chọn `#FEF9C3`; liên kết và focus dùng navy `#1E3A5F`. Bảng sắc độ Gold, mã HEX/RGB, các ví dụ HTML/CSS và token tải xuống được cập nhật cùng nhau. Chữ phụ trên nền sáng dùng `#334155`. Chú giải biểu đồ có ô màu lớn hơn, tên trạng thái, số lượng và phần trăm. Thanh tiến độ giữ navy dịu `#405D85`.
