# PITA AI QUAY HŨ – Web/PWA

## Có gì trong gói
- Website responsive, cài được như PWA trên Android khi được lưu trữ qua HTTPS.
- Tải ảnh chụp màn hình để xem trước và nhập kết quả quan sát.
- Lưu lịch sử trên trình duyệt, thống kê tần suất, xuất CSV.
- Kiểm tra định dạng đường dẫn game.

## Đưa lên GitHub một lần
1. Giải nén ZIP trên máy tính hoặc điện thoại.
2. Mở repository `PITA-AI-QUAY-HU` trên GitHub.
3. Chọn Add file → Upload files.
4. Tải toàn bộ nội dung bên trong thư mục này lên (giữ nguyên thư mục `icons`).
5. Commit changes.
6. Vào Settings → Pages → Build and deployment → Deploy from a branch → chọn `main` và `/ (root)` → Save.
7. Chờ GitHub Pages xuất bản, mở URL Pages bằng Chrome Android.
8. Chrome menu ⋮ → Add to Home screen / Install app.

## Lưu ý về APK
Gói này là website/PWA hoàn chỉnh ở mức giao diện và thống kê cục bộ, chưa phải APK Android độc lập. Để tạo APK cần đóng gói bằng Android Studio/Capacitor sau khi website được xuất bản. APK không thể tự động đọc màn hình trò chơi: Android yêu cầu người dùng cấp quyền MediaProjection và một ứng dụng Android native bổ sung.

## Giới hạn
- Không dự đoán chắc chắn kết quả ngẫu nhiên.
- Không lấy dữ liệu riêng tư, vượt đăng nhập, CAPTCHA hay cơ chế bảo vệ website.
- Trình duyệt thường chặn đọc nội dung trang khác do CORS; đường dẫn chỉ được kiểm tra cú pháp.
- Ảnh được xem trước trong trình duyệt; người dùng nhập kết quả quan sát để thống kê. Dữ liệu lịch sử lưu trên thiết bị hiện tại.
