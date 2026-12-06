# Địa Ngục Phán Quan — Sổ Luân Hồi

Ứng dụng web tĩnh bằng HTML, CSS và JavaScript, giao diện tiếng Việt.

## Chạy thử

Mở file `index.html` bằng trình duyệt. Không cần cài đặt máy chủ hay thư viện bên ngoài.

## Triển khai lên GitHub Pages

1. Đưa `index.html` và `README.md` vào thư mục gốc của repository.
2. Tạo thư mục `.github/workflows/`.
3. Đặt file `deploy.yml` vào `.github/workflows/deploy.yml`.
4. Đẩy mã nguồn lên nhánh `main`.
5. Trong repository, mở **Settings → Pages** và chọn **GitHub Actions** làm nguồn triển khai.
6. Mỗi lần cập nhật nhánh `main`, workflow sẽ triển khai website lên GitHub Pages.

## Cấu trúc tối thiểu

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Ghi chú

- Đây là website tĩnh; GitHub Pages có thể lưu trữ trực tiếp.
- Dữ liệu do ứng dụng lưu trên trình duyệt hiện tại sẽ phụ thuộc vào trình duyệt và thiết bị đang sử dụng.
