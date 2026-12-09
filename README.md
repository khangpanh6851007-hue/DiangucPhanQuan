# Địa Ngục Phán Quan — Sổ Luân Hồi

Website HTML thuần, giao diện tiếng Việt, chạy trực tiếp trên trình duyệt.

## Chạy website

1. Tải `index.html` trong dự án.
2. Mở `index.html` bằng trình duyệt hiện đại, hoặc triển khai lên GitHub Pages.
3. Dữ liệu mô phỏng được lưu cục bộ trên trình duyệt; xóa dữ liệu trình duyệt có thể làm mất dữ liệu đã lưu.

## Triển khai GitHub Pages

Workflow GitHub Actions được cung cấp trong `deploy.yml`.

1. Đưa `index.html` vào thư mục gốc của repository.
2. Tạo thư mục `.github/workflows/`.
3. Đặt file `deploy.yml` vào `.github/workflows/deploy.yml`.
4. Trên GitHub, mở **Settings → Pages** và chọn **GitHub Actions** làm nguồn triển khai.
5. Đẩy commit lên nhánh `main` hoặc chạy workflow thủ công trong tab **Actions**.

Sau khi workflow chạy thành công, GitHub Pages sẽ hiển thị URL website trong phần triển khai của repository.

## Cấu trúc tối thiểu

```text
repository/
├── index.html
└── .github/
    └── workflows/
        └── deploy.yml
```

## Ghi chú

- Dự án là website tĩnh; workflow không cần bước cài đặt package hoặc build framework.
- Các chức năng mang tên “mô phỏng” chỉ thay đổi giao diện và dữ liệu cục bộ của website. Chúng không ngắt kết nối mạng, điện thoại hay thiết bị ngoài đời.
- Không đưa mật khẩu, token hoặc dữ liệu cá nhân nhạy cảm vào repository công khai.

## Phiên bản tài liệu

Tài liệu triển khai GitHub Pages — 2026.
