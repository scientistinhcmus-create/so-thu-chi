# Sổ chi tiêu cá nhân 🎄

App ghi chi tiêu cá nhân giao diện Noel vẽ tay dễ thương (cây thông, vòng nguyệt quế, bánh gừng, người tuyết), thu học phí kèm biên lai và mã QR chuyển khoản (VietQR), nhắc phí hàng loạt, in biên lai, lập kế hoạch đầu tư.

- Mở trên máy tính: https://scientistinhcmus-create.github.io/so-thu-chi/
- Trên điện thoại: mở link trên → **Cài app** (Android: ⋮ → Cài đặt ứng dụng; iPhone Safari: Chia sẻ → Thêm vào MH chính).
- Đăng nhập bằng Gmail. Dữ liệu lưu theo từng tài khoản Google, tự đồng bộ giữa laptop và điện thoại, dùng được khi mất mạng.
- Chạy miễn phí trên GitHub Pages và Firebase (gói Spark). Dùng app không tốn token Claude.

## Các file

| File | Dùng để |
|---|---|
| `index.html` | Toàn bộ app (giao diện + chức năng) |
| `firebase-config.js` | Cấu hình Firebase, dự án `so-thu-chi-a31e7` |
| `firestore.rules` | Quy tắc bảo mật: mỗi người chỉ đọc, ghi dữ liệu của mình (đã publish) |
| `manifest.webmanifest`, `sw.js`, `icon*.svg`, `icon-*.png`, `apple-touch-icon.png` | Cài như app, chạy ngoại tuyến |

## Dữ liệu

Firestore: `thuchi/{uid}/data/meta` (cài đặt, học sinh, mục tiêu, kế hoạch) và `thuchi/{uid}/data/tx-YYYY-MM` (giao dịch theo tháng).

## Cập nhật

Sửa `index.html` → tải lên repo (Add file → Upload files) → Pages tự cập nhật sau 1–2 phút. App trên điện thoại tự lấy bản mới khi có mạng.
