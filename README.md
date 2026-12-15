# Quản lý & thêm sản phẩm — Linh Kiện Pin Tháp Mười

Mã nguồn Web App & cấu hình tự động đóng gói **APK Android** trên GitHub Actions với đầy đủ biểu tượng **PIN THÁP MƯỜI** và tên ứng dụng **`Quản lý & thêm sản phẩm`**.

## Cấu trúc thư mục
- `www/index.html`: Giao diện quản lý & thêm sản phẩm WooCommerce (đồng bộ 2 chiều REST API, khóa thanh tiêu đề, sao lưu JSON).
- `www/manifest.json`: Khai báo PWA & định danh ứng dụng.
- `www/icon-512.png`, `www/icon-192.png`, `assets/icon.png`: Biểu tượng ứng dụng **PIN THÁP MƯỜI** chuẩn độ phân giải cao.
- `capacitor.config.json` & `package.json`: Cấu hình đóng gói Android (`vn.io.linhkienpinthapmuoi.wooapp`).
- `.github/workflows/build-apk.yml`: Quy trình tự động xuất file `.apk` trực tiếp trên GitHub.

## Cách xuất file APK trên GitHub (không cần cài Android Studio)
1. Giải nén tệp ZIP này và tải toàn bộ các file/thư mục lên một Repository mới trên **GitHub**.
2. Vào tab **Actions** trên GitHub → chọn workflow **Build Android APK (Quản lý & thêm sản phẩm)** → nhấn **Run workflow** (hoặc tự chạy ngay khi vừa push code lên).
3. Chờ khoảng 2–3 phút hoàn tất, kéo xuống mục **Artifacts** và tải tệp **`Quan-Ly-Them-San-Pham-APK`** (bên trong có file `app-debug.apk` đã gắn sẵn icon và tên **Quản lý & thêm sản phẩm**).

> **Lưu ý cài đè không mất dữ liệu:** Khi cập nhật code mới trên GitHub và tải bản APK mới về cài đè lên điện thoại, toàn bộ dữ liệu sản phẩm và cấu hình đã lưu trong ứng dụng vẫn được giữ nguyên.
