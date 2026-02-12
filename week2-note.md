# Tuần 2: Xây dựng ứng dụng Note Taking cơ bản

## Giới thiệu

Ứng dụng cho phép người dùng quản lý các ghi chú cá nhân trong bộ nhớ (memory).

## Các tính năng đã hoàn thành

- Hiển thị danh sách ghi chú (ListView).
- Thêm ghi chú mới với kiểm tra tính hợp lệ của dữ liệu (Form Validation).
- Xem chi tiết từng ghi chú.

## Khó khăn và cách giải quyết

- **Lỗi SDK:** Gặp lỗi `dot-shorthands` do phiên bản Dart không khớp.
- **Giải quyết:** Cập nhật `sdk: '>=3.11.0 <4.0.0'` trong `pubspec.yaml` và chạy `flutter pub get`.

## Cách chạy dự án

1. Mở terminal và di chuyển vào thư mục `week2`.
2. Chạy lệnh `flutter pub get`.
3. Nhấn `F5` trên VS Code (chọn Chrome hoặc thiết bị Android).
