# Phao Lô B.Club – Quản lý sân cầu lông

Ứng dụng PWA chạy trên iPhone, Android và máy tính. Có thể cài ra màn hình chính và hỗ trợ offline sau lần tải đầu tiên.

## Chức năng
- Theo dõi số người có mặt, trên sân, hàng chờ và số sân đang sử dụng.
- Quản lý 4 sân, tối đa 4 người mỗi sân (2 người đang đánh và 2 người ở lượt kế tiếp).
- Đồng hồ thời gian chơi và thời gian chờ của từng người.
- Thêm, sửa người chơi; ghi nhận giới tính, trình độ và lượt đã chơi.
- Kết thúc set, luân chuyển người chơi và cập nhật thống kê.
- Lọc người đã đánh/chưa đánh; xuất CSV.
- Sao lưu/khôi phục JSON; dữ liệu hiện lưu trên thiết bị bằng localStorage.

## GitHub Pages
1. Vào **Settings → Pages** của repository.
2. Chọn **Deploy from a branch**, branch `main`, folder `/ (root)`, rồi Save.
3. Mở URL Pages được GitHub cung cấp.
4. iPhone: mở bằng Safari → Share → Add to Home Screen. Android: mở bằng Chrome → menu → Install app / Add to Home screen.

## Lưu ý
Phiên bản này lưu dữ liệu cục bộ trên từng điện thoại, chưa đồng bộ nhiều thiết bị. Muốn nhiều nhân viên cùng cập nhật dữ liệu tức thời cần bổ sung backend và cơ chế đăng nhập.
