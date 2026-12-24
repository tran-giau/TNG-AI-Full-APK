# TNG AI 1.0 — Ứng dụng Android (Giữ nguyên 100% giao diện & tính năng bản Web V256)

Dự án đóng gói trọn bộ **TNGAI_256.html** vào ứng dụng Android Native bằng **Kotlin** kèm:
- Tăng tốc phần cứng GPU (`LAYER_TYPE_HARDWARE`) & WebViewAssetLoader HTTPS cục bộ (`https://appassets.androidplatform.net/`).
- Giữ nguyên **100% giao diện Liquid Glass, hiệu ứng morph lò xo 0.02 ↔ 1, Hòm thư, Thông báo, Thời tiết/Lịch/Đồng hồ, Studio cắt ảnh, Sổ ghi chú, Quản lý tài khoản, Live 3D** giống hệt bản web.
- Tích hợp sâu Android: nút Back thông minh, đổi màu thanh trạng thái theo Sáng/Tối, chọn ảnh/tệp, micro/camera/GPS, tải tệp thẳng vào `Downloads/TNG AI`.

## Cách build ra file `.apk` trong 2 phút trên GitHub Actions

1. Tạo một kho GitHub mới (ví dụ `TNG-AI-Full-APK`), để chế độ **Public**.
2. Giải nén toàn bộ file trong `TNGAI_FullWeb_Android.zip` và tải lên kho đó.
3. Nếu trình duyệt ẩn thư mục `.github`, vào **Add file → Create new file**, đặt tên `.github/workflows/build-apk.yml` và dán nội dung file workflow vào rồi **Commit changes**.
4. Sang tab **Actions** → chờ ~2 phút hiện tích xanh → tải **`TNG-AI-1.0-FullWeb-APK`** trong mục **Artifacts** và giải nén cài file `TNG-AI-1.0-FullWeb.apk`.
