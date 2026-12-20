# Đếm Ngày (GitHub Pages PWA)

Bộ mã nguồn hoàn chỉnh để chạy trực tiếp trên **GitHub Pages** và bấm **Thêm vào màn hình chính** như app thật.

## Cách đưa lên GitHub Pages
1. Tạo 1 repository mới trên GitHub (ví dụ `dem-ngay`).
2. Tải toàn bộ 5 file trong thư mục này (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) lên nhánh `main`.
3. Vào **Settings → Pages → Source**, chọn nhánh `main` (thư mục `/root`) rồi bấm **Save**.
4. Chờ 1–2 phút, mở link `https://<ten-github>.github.io/dem-ngay/` trên điện thoại.

## Thêm vào màn hình chính
- **iPhone (Safari):** Bấm nút Chia sẻ → **Thêm vào MH chính (Add to Home Screen)**.
- **Android (Chrome):** Bấm menu `⋮` → **Cài đặt ứng dụng / Thêm vào màn hình chính**.

Dữ liệu được lưu cục bộ trên trình duyệt (`localStorage`). Bạn có thể dùng mục **Cài đặt → Sao lưu dữ liệu (Xuất JSON)** để giữ bản dự phòng khi đổi máy.
