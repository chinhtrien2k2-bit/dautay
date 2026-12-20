# LỊCH VIỆT (Android)

Ứng dụng lịch âm/dương Việt Nam, giao diện native Android.

## Cấu hình
- Application ID: `vn.lichviet.app`
- Min SDK: 23 (Android 6.0)
- Compile/Target SDK: 35
- Múi giờ tính lịch: UTC+7
- Giao diện sáng/tối đọc theo chế độ hệ thống khi khởi động.

## Chức năng MVP trong mã nguồn
- Lưới lịch dương theo tháng, chọn ngày, chuyển tháng, quay về hôm nay.
- Tính ngày âm Việt Nam bằng thuật toán thiên văn (new moon / solar longitude), múi giờ UTC+7.
- Hiển thị Can Chi ngày, tháng, năm; tiết khí; ngày sóc/rằm.
- Phân loại ngày hoàng đạo/hắc đạo theo bảng ngày chi dân gian được mã hóa trong `Lunar.isHoangDao`.

## Build APK
Mở thư mục này bằng Android Studio, cài Android SDK Platform 35, chạy Gradle Sync, sau đó chọn **Build > Build APK(s)**.

## Giới hạn cần kiểm định
Môi trường tạo tệp hiện tại không có Android SDK hoặc Gradle và không có kết nối tải bộ công cụ, nên chưa thể biên dịch/xác minh APK tại đây. Đây là mã nguồn MVP, không phải APK đã cài thử. Trước khi phát hành rộng rãi cần đối chiếu kết quả âm lịch với bộ ngày chuẩn Việt Nam cho nhiều năm, đặc biệt năm có tháng nhuận và ngày sát thời điểm sóc; đồng thời xác nhận quy ước hoàng đạo/hắc đạo mong muốn vì các lịch dân gian có thể khác nhau.
