# Ngân Hàng Tu Tiên
1. Tạo project Spark tại https://console.firebase.google.com/ (không cần bật Analytics).
2. Project settings > General > Your apps > Web. Sao chép cấu hình firebaseConfig vào firebase-config.js, giữ export const config = ...
3. Authentication > Sign-in method > Anonymous > Enable.
4. Firestore Database > Create database > Standard > Production mode. Chọn khu vực phù hợp. Dán nội dung firestore.rules vào Rules rồi Publish.
5. Trên máy tính cài Node.js LTS. Mở terminal trong thư mục giải nén. Chạy npm install -g firebase-tools, firebase login, firebase use --add (chọn project vừa tạo), firebase deploy --only hosting,firestore:rules.
6. Mở Hosting URL được in ra. Hai người mở link trên hai thiết bị, nhập đạo hiệu và cùng mã phòng. Kiểm tra bảng xếp hạng, chat và nút mời.
Lưu ý: mã phòng không phải mật khẩu, người đăng nhập ẩn danh có thể đọc các phòng. Không nhập thông tin khách hàng. Xóa dữ liệu trình duyệt có thể mất tài khoản ẩn danh. Chưa có kiểm thử Firebase thực tế; quy tắc giới hạn thao tác cơ bản, không chống bot hoàn toàn. Gói miễn phí có hạn mức; chat và bảng xếp hạng realtime tiêu tốn lượt đọc. Không bật thanh toán nếu muốn tránh phí.
