# Địa Ngục Phán Quan — Sổ Luân Hồi

Website tĩnh chạy trực tiếp trên trình duyệt, được xây dựng bằng HTML, CSS và JavaScript.

## Chạy trên máy

1. Tải hoặc clone repository về máy.
2. Đặt `index.html` ở thư mục gốc repository.
3. Mở `index.html` bằng trình duyệt.

Không cần cài Node.js, không cần lệnh build và không cần máy chủ backend.

## Triển khai GitHub Pages

1. Tạo repository trên GitHub.
2. Đưa `index.html`, `README.md` và thư mục `.github/workflows/` vào nhánh `main`.
3. Mở **Settings → Pages**.
4. Trong **Build and deployment**, chọn **GitHub Actions** làm nguồn triển khai.
5. Push thay đổi lên nhánh `main` (hoặc chạy workflow thủ công trong tab **Actions**).
6. Chờ workflow **Deploy to GitHub Pages** hoàn tất; URL website sẽ hiển thị trong phần **Settings → Pages**.

Workflow nằm tại `.github/workflows/deploy.yml` và tự triển khai website khi có push lên `main` hoặc khi chạy thủ công.

## Dữ liệu và quyền riêng tư

- Website là website tĩnh; không có backend hoặc cơ sở dữ liệu máy chủ đi kèm.
- Các dữ liệu trò chơi được lưu trong `localStorage` của trình duyệt đang sử dụng.
- Xóa dữ liệu trang web hoặc đổi trình duyệt/thiết bị có thể làm mất hoặc không thấy dữ liệu đã lưu. Hãy dùng chức năng sao lưu trong website nếu cần giữ dữ liệu.
- Các chức năng mô phỏng chỉ tác động đến giao diện và dữ liệu cục bộ của website; không điều khiển mạng, thiết bị hoặc liên lạc ngoài đời.

## Cấu trúc tối thiểu

```text
repository/
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Bản quyền

Thêm thông tin giấy phép và tác giả tại đây nếu dự án có giấy phép phân phối riêng.
