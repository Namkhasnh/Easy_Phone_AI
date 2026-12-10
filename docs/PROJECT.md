# Khởi tạo dự án và yêu cầu — EasyPhoneK

Bắt đầu dự án: 08/11/2026 · Cập nhật hồ sơ: 10/12/2026

## 1. Mục tiêu

Xây dựng trợ lý trên iPhone giúp người dùng làm việc hằng ngày bằng một câu tiếng Việt. App soạn sẵn việc cần làm, người dùng kiểm tra rồi xác nhận.

| Mã | Mục tiêu | Đạt khi |
|---|---|---|
| MT1 | Hiểu yêu cầu tiếng Việt | Câu nói hoặc câu gõ trở thành bản nháp sửa được |
| MT2 | Làm được việc thật trên iPhone | Lịch, lời nhắc, gọi điện, tin nhắn và chỉ đường chạy trên iPhone thật |
| MT3 | An toàn | Không tự gửi, không tự gọi, không báo sai kết quả |
| MT4 | Dễ dùng | Làm được mọi luồng chính với chữ lớn và VoiceOver |
| MT5 | Chi phí thấp | Chi phí AI không quá 1 USD mỗi tháng, các dịch vụ khác dùng gói miễn phí |

## 2. Phạm vi

| Trong phạm vi | Ngoài phạm vi |
|---|---|
| Nhập bằng giọng nói, chữ hoặc một ảnh | Tự điều khiển ứng dụng khác |
| Lịch, lời nhắc, danh bạ, gọi điện, tin nhắn, chỉ đường | Đặt xe, đặt đồ ăn (US-13), thanh toán |
| Tóm tắt Gmail và soạn thư nháp | Tự gửi email |
| Âm lịch, ngày giỗ | Lịch lặp lại theo dương lịch, mời nhiều người |
| Hướng dẫn dùng điện thoại, cảnh báo lừa đảo | Thực hiện chuyển tiền |
| Tài khoản, lượt dùng AI, gói Premium thử nghiệm | Thu tiền thật, đưa lên App Store |

## 3. Bên liên quan

| Bên | Quan tâm đến |
|---|---|
| Người dùng iPhone nói tiếng Việt | Nhanh, hiểu đúng, không làm sai |
| Người lớn tuổi | Dễ đọc, ít bước, tránh bị lừa |
| Người thân, người nhận cuộc gọi và tin nhắn | Không bị gọi hay nhắn nhầm |
| Sinh viên thực hiện | Hoàn thành trong 4 tuần, chi phí thấp |
| Giảng viên | Quản lý dự án rõ ràng, sản phẩm chạy được |
| Nhà cung cấp dịch vụ (Apple, Google, OpenAI, Supabase, máy chủ) | Dùng đúng điều khoản và giới hạn |

## 4. Yêu cầu chức năng

Tiêu chí chi tiết của từng story nằm trong [USER-STORIES.md](USER-STORIES.md).

| Mã | Hệ thống phải… | User story |
|---|---|---|
| CN01 | Cho mở nhanh vào chế độ nghe | US-01 |
| CN02 | Chuyển câu nói hoặc câu gõ thành bản nháp, hỏi thêm khi thiếu thông tin | US-02 |
| CN03 | Cho xem lại, sửa và xác nhận trước khi thực hiện | US-02 |
| CN04 | Đọc thông tin từ một ảnh để tạo lịch hoặc lời nhắc | US-03 |
| CN05 | Xem, tạo, sửa, xóa lịch và báo trùng lịch | US-04 |
| CN06 | Tạo, hoàn thành, hoãn, sửa, xóa lời nhắc | US-05 |
| CN07 | Tìm người trong danh bạ, cho chọn khi có nhiều kết quả | US-06 |
| CN08 | Mở cuộc gọi và soạn sẵn tin nhắn | US-07, US-08 |
| CN09 | Tìm địa điểm, lưu nơi hay đến, mở chỉ đường | US-09 |
| CN10 | Lưu lịch sử và cho làm tiếp việc dở | US-10, US-17 |
| CN11 | Đăng nhập, quản lý lượt dùng AI, xóa tài khoản | US-11 |
| CN12 | Tóm tắt thư mới, lưu thư soạn vào Thư nháp | US-12 |
| CN13 | Đổi ngày âm – dương, tạo lịch giỗ nhiều năm | US-14 |
| CN14 | Hướng dẫn từng bước, cảnh báo khi câu hỏi liên quan đến tiền | US-15 |

## 5. Yêu cầu phi chức năng

| Nhóm | Yêu cầu |
|---|---|
| Hiệu năng | Mỗi lần gọi máy chủ chờ tối đa 20 giây; nếu vẫn lỗi thì báo rõ và giữ bản nháp |
| Độ tin cậy | Mất mạng, tắt app hoặc chuyển ứng dụng không làm mất bản nháp; thử lại không tạo trùng |
| Khả năng sử dụng | Tiếng Việt đơn giản; nút chính cao từ 56 pt; tối đa 2 nút chính mỗi màn hình |
| Trợ năng (US-16) | Làm được bằng chữ và nút; hỗ trợ cỡ chữ lớn nhất và VoiceOver; độ tương phản từ 4,5:1 |
| Bảo mật | Khóa AI chỉ nằm ở máy chủ; mỗi người chỉ đọc được dữ liệu của mình |
| Quyền riêng tư | Chỉ gửi dữ liệu cần thiết; máy chủ không ghi nội dung người dùng vào log |
| Chi phí | Giới hạn lượt AI mỗi người mỗi ngày và tổng chi phí mỗi tháng |

## 6. Dữ liệu

| Dữ liệu | Nơi xử lý | Quy tắc |
|---|---|---|
| Danh bạ, lịch, lời nhắc, địa chỉ đã lưu | Trên iPhone | Không tải toàn bộ lên máy chủ |
| Bản nháp, lịch sử, tên gọi như "mẹ" | Lưu trên iPhone | Người dùng xóa được |
| Câu yêu cầu, chữ đọc từ ảnh | Máy chủ và AI | Chỉ dùng để xử lý yêu cầu |
| Ghi âm, ảnh | Ưu tiên xử lý trên iPhone | Chỉ gửi đi khi iPhone không xử lý được |
| Thư Gmail | Máy chủ và AI | Chỉ khi người dùng đã kết nối; mã truy cập được mã hóa |
| Tài khoản, gói, số lượt đã dùng | Cơ sở dữ liệu trên máy chủ | Xóa khi người dùng xóa tài khoản |

## 7. Quyền truy cập

App chỉ xin quyền khi cần dùng lần đầu và giải thích trước. Nếu bị từ chối, app nói rõ việc gì vẫn làm được.

| Quyền | Dùng để |
|---|---|
| Micro, nhận dạng giọng nói | Nghe yêu cầu |
| Lịch, Lời nhắc | Xem và thay đổi sau khi xác nhận |
| Danh bạ | Tìm đúng người |
| Camera, Ảnh | Chụp hoặc chọn giấy tờ |
| Vị trí | Tìm địa điểm gần người dùng |
| Gmail | Đọc thư, tạo thư nháp |

## 8. Ràng buộc và giả định

**Ràng buộc**
- Một người thực hiện trong 4 tuần.
- Chạy trên iPhone từ iOS 18. Tài khoản Apple miễn phí nên phải cài lại app sau 7 ngày.
- iOS không cho app tự gửi tin nhắn SMS hoặc điều khiển ứng dụng khác.

**Giả định**
- Người dùng có mạng khi cần AI và có tài khoản Google.
- Nhu cầu của người dùng chưa được khảo sát, cần kiểm chứng bằng dùng thử.

## 9. Tiêu chí nghiệm thu

| Mã | Tiêu chí | Cách kiểm tra |
|---|---|---|
| NT01 | Một câu nói tạo được lịch và lời nhắc trên iPhone | Xem trong ứng dụng Lịch và Lời nhắc |
| NT02 | Trùng tên thì phải chọn, tin nhắn chỉ gửi khi người dùng bấm Gửi | Thử với hai người cùng tên |
| NT03 | Không có thay đổi nào khi chưa được xác nhận hoặc cho phép trước | Dừng ở màn hình xem lại |
| NT04 | Thử lại không tạo trùng | Gửi lại cùng một yêu cầu |
| NT05 | Mất mạng, tắt app, từ chối quyền không làm mất bản nháp | Thử từng tình huống |
| NT06 | Không báo "đã xong" khi chỉ mở ứng dụng khác | Thử gọi điện và chỉ đường |
| NT07 | Hết lượt AI thì máy chủ chặn, việc không cần AI vẫn dùng được | Dùng hết lượt của tài khoản thử |
| NT08 | Luồng chính dùng được với cỡ chữ lớn nhất và VoiceOver | Thử trên iPhone |
| NT09 | Thư soạn chỉ nằm trong Thư nháp | Xem trong Gmail |
| NT10 | Ngày giỗ đúng ngày dương và không trùng trong 5 năm | So với lịch âm |
| NT11 | Câu hỏi về tiền luôn có cảnh báo lừa đảo | Thử các câu hỏi mẫu |
| NT12 | Chạy được kịch bản demo từ đầu đến cuối | Demo trên iPhone |
