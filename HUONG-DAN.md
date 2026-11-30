# Nhịp Khỏe — bản độc lập

Bản này **không cần tài khoản Claude**. Toàn bộ ứng dụng nằm trong thư mục này: React, giao diện và biểu tượng đã được đóng gói sẵn trong `index.html`. Dữ liệu chỉ lưu trên thiết bị bạn dùng. Sau lần mở đầu tiên, app chạy được cả khi không có mạng.

| Tệp | Công dụng |
|---|---|
| `index.html` | Toàn bộ ứng dụng (mở trực tiếp được) |
| `manifest.webmanifest`, `sw.js` | Cho phép cài lên màn hình chính và chạy offline |
| `icon-*.png`, `apple-touch-icon.png` | Biểu tượng app |

---

## Bước 1 — Lấy dữ liệu từ bản cũ (làm ngay khi còn dùng Claude)

1. Mở ứng dụng Nhịp Khỏe bản trong Claude.
2. Bấm **Sao lưu**, rồi **Xuất file JSON**.
3. Cất file `nhip-khoe-YYYY-MM-DD.json` vào iCloud Drive, Google Drive hoặc gửi email cho chính bạn.

> File này chứa hồ sơ, nhật ký ăn uống, lịch tập, món tự tạo và số đo. Không có nó, bản mới sẽ bắt đầu trống.

## Bước 2 — Đưa app lên mạng (để cài lên điện thoại/iPad)

iPhone và iPad chỉ cài được app web từ một địa chỉ `https://`. Cách miễn phí và lâu dài là **GitHub Pages**:

1. Tạo tài khoản tại https://github.com (miễn phí).
2. Bấm **New repository**. Đặt tên, ví dụ `nhip-khoe`, chọn **Public**, rồi bấm **Create repository**.
3. Bấm **uploading an existing file**, kéo **tất cả tệp trong thư mục này** vào, rồi bấm **Commit changes**.
4. Vào **Settings → Pages**. Ở mục *Branch*, chọn `main` và `/ (root)`, rồi bấm **Save**.
5. Sau 1–2 phút, app có địa chỉ dạng `https://<tên-bạn>.github.io/nhip-khoe/`.

Cách khác: kéo cả thư mục vào https://app.netlify.com/drop. Cần tạo tài khoản Netlify miễn phí để giữ trang lâu dài.

> Ai có địa chỉ đều xem được *mã* của app, nhưng **dữ liệu của bạn không bao giờ rời khỏi thiết bị**. Không có máy chủ nào lưu dữ liệu.

## Bước 3 — Cài lên màn hình chính

- **iPhone/iPad:** mở địa chỉ trên bằng **Safari**, bấm nút **Chia sẻ**, chọn **Thêm vào MH chính**.
- **Android:** mở bằng **Chrome**, bấm menu **⋮**, chọn **Cài đặt ứng dụng** (hoặc **Thêm vào MH chính**).
- **Máy tính:** Chrome/Edge có nút cài đặt ở thanh địa chỉ. Bạn cũng có thể nhấp đúp `index.html` để dùng ngay, không cần lên mạng.

## Bước 4 — Nhập dữ liệu cũ

1. Mở app **từ biểu tượng trên màn hình chính**, không phải từ tab Safari. Trên iPhone, hai nơi này lưu dữ liệu riêng.
2. Bấm **Sao lưu**, rồi **Chọn file .json**, chọn file ở Bước 1, rồi bấm **Xác nhận thay thế**.

Làm như vậy trên từng thiết bị bạn muốn dùng.

---

## Phân tích ảnh bữa ăn (tùy chọn)

Bản độc lập dùng **API key của riêng bạn**:

1. Lấy key:
   - Gemini (Google): https://aistudio.google.com/apikey — đây là lựa chọn mặc định.
   - Hoặc Claude (Anthropic): https://console.anthropic.com/settings/keys
2. Trong app, vào **Thực đơn**, bấm **Chụp ảnh bữa ăn**, dán key, chọn nhà cung cấp, rồi bấm **Lưu**.
3. Chụp ảnh. AI liệt kê món, số gram và calo/macro. Bạn sửa lại nếu cần, rồi thêm vào bữa.

Lưu ý:
- Key chỉ lưu trên thiết bị đó và **không nằm trong file sao lưu**. Đừng gửi key cho ai.
- Phí tính theo tài khoản của bạn với nhà cung cấp.
- Nếu nhà cung cấp đổi tên model, sửa ở ô **Model** trong Cài đặt AI. Mặc định là `gemini-3.5-flash-lite` / `claude-haiku-5-5`.
- Ước tính từ ảnh có thể lệch 20–30%.

Mọi tính năng khác (Dashboard, lịch tập, đồng hồ, kho 35 món, gợi ý thực đơn, biểu đồ tiến độ) chạy hoàn toàn không cần key và không cần mạng.

## Sao lưu — rất quan trọng

Bản độc lập **không đồng bộ** giữa các máy và không có bản sao trên mạng. Hãy làm như sau:

- **Mỗi tuần xuất file một lần.** Khi đã quá 7 ngày chưa sao lưu, nút Sao lưu sẽ có chấm cam.
  - Trên iPhone, Xuất file sẽ mở menu Chia sẻ. Chọn **Lưu vào Tệp** (iCloud Drive).
- **Xóa biểu tượng app hoặc xóa dữ liệu trang web trong Safari sẽ xóa luôn dữ liệu.** Hãy xuất file trước.
- Muốn chuyển sang máy mới: Xuất ở máy cũ, rồi Nhập ở máy mới.

## Cập nhật phiên bản mới

Thay các tệp trên GitHub bằng tệp mới (giữ nguyên tên). Lần mở app tiếp theo khi có mạng sẽ tự tải bản mới; có thể cần đóng hẳn app rồi mở lại một lần. Dữ liệu không bị ảnh hưởng.
