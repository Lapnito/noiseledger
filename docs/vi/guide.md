# NoiseLedger: Spectrum Analyzer - hướng dẫn

Do nhà phát triển (lapnito.cz s.r.o.) duy trì. Đã đối chiếu với các cửa hàng ứng dụng vào 2026-11-27.

Hướng dẫn này cho biết cách đo mức âm thanh, ghi suốt đêm và xuất báo cáo bằng NoiseLedger.

## Cần gì để dùng NoiseLedger?

Bạn cần một chiếc iPhone hoặc điện thoại Android đã cài NoiseLedger. Ứng dụng dùng micro tích hợp của điện thoại, nên cần quyền truy cập micro. Bạn không cần tài khoản, gói thuê bao hay kết nối internet.

## Làm sao đo một căn phòng ồn đến mức nào?

1. Cài NoiseLedger từ cửa hàng ứng dụng dành cho điện thoại của bạn. Xem [Nơi tải](availability.md).
2. Mở ứng dụng và cho phép truy cập micro.
3. Chọn trọng số tần số: A, C hoặc Z. README của nhà phát triển khuyên dùng trọng số A cho khiếu nại tiếng ồn, tiếng ồn nơi làm việc và các vấn đề về giấc ngủ.
4. Chọn đáp ứng: FAST cho tiếng ồn đột ngột, SLOW cho âm thanh ổn định như quạt thông gió hoặc tiếng xe cộ ở xa.
5. Đọc giá trị dB trực tiếp cùng MIN, Leq và MAX.
6. Nếu xuất hiện cảnh báo quá tải (clipping), micro đã chạm giới hạn.

## Làm sao để kết quả đo gần với máy đo thật hơn?

1. Chạy trình hướng dẫn hiệu chuẩn.
2. Điều chỉnh cho đến khi kết quả khớp với máy đo mức âm thanh tham chiếu.

Trên iPhone, mô tả trên App Store nêu có sẵn hồ sơ bù cho khoảng 30 mẫu iPhone.

## Làm sao ghi tiếng ồn suốt đêm?

1. Bắt đầu một phiên ghi suốt đêm. Trang Google Play có nêu cài đặt sẵn cho đêm yên tĩnh.
2. Đặt hẹn giờ tự dừng nếu bạn muốn phiên ghi tự kết thúc.
3. Sau đó, tìm phiên ghi trong lịch sử nhật ký tiếng ồn.

## Làm sao xuất báo cáo để làm bằng chứng?

1. Mở phép đo trong lịch sử nhật ký tiếng ồn.
2. Thêm thẻ, ghi chú hoặc điểm đánh dấu để sau này dễ hiểu bản ghi.
3. Xuất báo cáo PDF nhiều trang có biểu đồ, số liệu thống kê và bảng vượt ngưỡng.
4. Hoặc xuất CSV hay PNG qua bảng chia sẻ tiêu chuẩn.

## Làm sao kiểm tra mức phơi nhiễm tiếng ồn ở nơi làm việc?

1. Mở máy đo liều tiếng ồn.
2. Chọn tiêu chuẩn: NIOSH (85 dB, hệ số trao đổi 3 dB) hoặc OSHA (90 dB, 5 dB).
3. Đọc liều trực tiếp theo %, TWA và thời gian dự kiến đến giới hạn hằng ngày.

Đây là kiểm tra không chính thức, không phải phép đo tuân thủ. Xem [Giới hạn](limitations.md).

## Làm sao xóa dữ liệu của tôi?

Bạn có thể xóa toàn bộ dữ liệu bất cứ lúc nào trong Settings (Cài đặt), như trang Google Play đã nêu.

## Làm sao đo tiếng ồn mà không cần ứng dụng?

Dùng máy đo mức âm thanh Class 1 hoặc Class 2 đã hiệu chuẩn. Trang Google Play khuyên dùng loại này cho các phép đo pháp lý, tuân thủ quy định nơi làm việc hoặc liên quan đến an toàn.
