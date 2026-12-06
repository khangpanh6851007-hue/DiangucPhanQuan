# ĐỊA NGỤC PHÁN QUAN — MINH GIỚI ULTRA HD

Website tương tác chủ đề huyền huyễn Minh Giới, xây dựng bằng HTML, CSS và JavaScript thuần. Giao diện dark fantasy đỏ – đen – vàng; có thể chạy trực tiếp trên trình duyệt hoặc triển khai bằng GitHub Pages.

## Tính năng

- Hồ sơ phán quan, lưu trữ cục bộ và xuất TXT
- Tự động phân xử, bảng xếp hạng nghiệp và 18 tầng địa ngục
- Giấy triệu hồi, in bản án và tra cứu mã hồ sơ
- Sổ Sinh Tử, Phiên Tòa Địa Phủ và Tứ Đại Phán Quan
- Bản đồ Minh Giới, bản đồ phối cảnh 3D và thống kê
- Vương Triều Minh Giới với hệ thống chức vụ, tu luyện, nhiệm vụ và lãnh địa
- Ngân Khố Âm Phủ và Ngân Hàng Âm Phủ
- Đại Điện Thiên Tử, Kho Báu Thần Bí và Boss Đại Náo Địa Ngục
- Độ Kiếp Thăng Cấp, Bang Hội Minh Giới và Cường Hóa Thần Binh
- Chợ Đen Âm Phủ, Chiến Tranh Tam Giới và Thành Tựu Huyền Thoại
- Trung Tâm Quản Trị Tối Cao cục bộ và sao lưu dữ liệu JSON

## Chạy website

1. Tải hoặc clone repository về máy.
2. Mở `index.html` bằng trình duyệt hiện đại.

Không cần cài đặt package hay chạy máy chủ ứng dụng cho bản tĩnh.

## Triển khai bằng GitHub Pages

Workflow `deploy.yml` trong repository sẽ tự động triển khai nội dung repository lên GitHub Pages khi push lên nhánh `main` hoặc khi chạy thủ công.

1. Đưa `index.html`, `README.md` và workflow vào repository.
2. Đặt workflow tại `.github/workflows/deploy.yml`.
3. Trên GitHub, mở **Settings → Pages** và chọn **GitHub Actions** làm nguồn triển khai.
4. Push commit lên nhánh `main`; theo dõi tiến trình trong tab **Actions**.

## Dữ liệu và quyền riêng tư

- Hồ sơ và tiến trình trò chơi được lưu trong `localStorage` của trình duyệt trên thiết bị hiện tại.
- Dữ liệu không tự đồng bộ giữa các trình duyệt hoặc thiết bị.
- Hãy dùng chức năng sao lưu/xuất dữ liệu trong website trước khi xóa dữ liệu trình duyệt hoặc đổi thiết bị.
- Khu vực quản trị là công cụ cục bộ phía trình duyệt, không phải hệ thống xác thực hoặc quản trị máy chủ nhiều người dùng.

## Công nghệ

- HTML5
- CSS
- JavaScript thuần
- Browser `localStorage`
- GitHub Pages và GitHub Actions

## Giấy phép

Chưa khai báo giấy phép. Nếu muốn cho phép người khác sử dụng, sửa đổi hoặc phân phối mã nguồn, hãy bổ sung tệp giấy phép phù hợp.
