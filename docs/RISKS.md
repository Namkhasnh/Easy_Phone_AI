# Rủi ro và chất lượng — EasyPhoneK

Bắt đầu dự án: 08/11/2026 · Cập nhật hồ sơ: 10/12/2026

## 1. Danh sách rủi ro

Khả năng và ảnh hưởng được đánh giá theo 3 mức: Cao, Vừa, Thấp.

| Mã | Rủi ro | Khả năng | Ảnh hưởng | Dấu hiệu | Phòng ngừa | Khi xảy ra |
|---|---|---|---|---|---|---|
| R01 | AI hiểu sai yêu cầu | Cao | Vừa | Sai ngày giờ, thiếu thông tin trong bản nháp | Luôn cho xem lại; ngày không rõ thì hỏi | Người dùng sửa bản nháp; thêm câu lỗi vào bộ thử |
| R02 | Gọi hoặc nhắn nhầm người | Vừa | Cao | Nhiều người trùng tên | Bắt buộc chọn người; người dùng tự bấm Gửi | Hủy ở màn hình của iPhone |
| R03 | Máy chủ hoặc AI chậm, ngừng hoạt động | Vừa | Cao | Chờ lâu, báo lỗi kết nối | Giữ máy chủ hoạt động; câu đơn giản xử lý trên máy | Giữ bản nháp, cho thử lại |
| R04 | Chi phí AI vượt 5 USD mỗi tháng | Thấp | Vừa | Chi phí ghi nhận tăng nhanh | Giới hạn lượt mỗi người và tổng chi phí | Máy chủ tự dừng gọi AI |
| R05 | Lộ khóa bí mật hoặc dữ liệu cá nhân | Thấp | Cao | Khóa xuất hiện trong Git hoặc log | Khóa để ngoài Git; không ghi nội dung người dùng vào log | Thu hồi và thay khóa ngay |
| R06 | App hết hạn cài đặt trước ngày thi | Cao | Cao | App không mở được sau 7 ngày | Cài lại 1–2 ngày trước ngày thi | Chiếu video demo quay sẵn |
| R07 | Không kịp hoàn thành trong 4 tuần | Cao | Cao | Việc trong [PLAN.md](PLAN.md) trễ hạn | Làm phần chính trước, chia nhỏ việc | Bỏ phần chưa cần, ghi rõ là chưa làm |
| R08 | Phạm vi tăng liên tục | Cao | Vừa | Có thêm ý tưởng khi việc cũ chưa xong | Ghi lý do và ảnh hưởng trước khi nhận thêm | Chuyển sang hướng phát triển |
| R09 | App không hợp với người dùng thật | Vừa | Cao | Người thử không tự làm xong việc | Cho người thật dùng thử | Sửa chỗ khó nhất trước |
| R10 | Chạy tốt trên máy ảo nhưng lỗi trên iPhone | Vừa | Cao | Lỗi về quyền, micro, danh bạ | Thử trên iPhone sau mỗi giai đoạn | Ghi lỗi, sửa, thử lại |
| R11 | Phụ thuộc vào AI khi lập trình, khó giải thích code | Vừa | Cao | Không nói được một phần code dùng để làm gì | Đọc lại thiết kế và luồng chính, tự chạy thử | Ôn lại phần chưa rõ trước ngày thi |
| R12 | Mất mạng khi demo | Vừa | Cao | Wi-Fi yếu | Chuẩn bị 4G và video | Demo phần chạy trên máy |

**Ưu tiên xử lý trước ngày thi:** R06, R07, R10, R11.

## 2. Rủi ro đã xảy ra

| Ngày | Sự việc | Rủi ro | Cách xử lý | Commit |
|---|---|---|---|---|
| 10/11 | Dừng ghi âm làm mất câu vừa nói trên iPhone | R10 | Giữ lại chữ đã nghe được | `dcb078a` |
| 11/11 | Thiếu khai báo quyền, có thể làm app bị tắt | R10 | Bổ sung đủ khai báo | `8ce0bb5` |
| 12/11 | Màn hình chọn danh bạ bị treo | R10 | Sửa thứ tự mở màn hình | `73c948d` |
| 19/11 | Google Cloud không nhận thẻ thanh toán | R03 | Chuyển sang Render | `d736afb` |
| 22/11 | Yêu cầu gửi lúc mất mạng không hiện lại để làm tiếp | R03 | Đưa vào danh sách "Chưa gửi được" | `aa41f1a` |
| 27/11 | AI tự chuyển ngày đã qua sang năm sau | R01 | Hỏi lại người dùng | `fe790fa` |
| 10/12 | Thử trên iPhone xong sau hạn 04/12 | R07 | Hoàn tất toàn bộ danh sách kiểm tra, cập nhật kế hoạch | `5bf184f` |

## 3. Tiêu chí chất lượng

| Mặt | Tiêu chí | Cách kiểm tra |
|---|---|---|
| Đúng chức năng | Đạt tiêu chí chấp nhận trong [USER-STORIES.md](USER-STORIES.md) | Thử từng story |
| An toàn | Không thực hiện khi chưa được xác nhận hoặc cho phép trước | Kiểm thử tự động và thử trên iPhone |
| Trung thực | Không báo "đã xong" khi chưa kiểm tra được | Kiểm thử mọi chuyển trạng thái |
| Độ chính xác của AI | Đúng từ 90% bộ câu thử (đặt ngày 27/11, sau khi đã có kết quả đo) | Chạy bộ câu thử với AI thật |
| Độ tin cậy | Không mất bản nháp, không tạo trùng | Thử mất mạng, tắt app, gửi lại |
| Bảo mật | Không có khóa bí mật trong Git; mỗi người chỉ đọc được dữ liệu của mình | Rà soát repo, kiểm thử cơ sở dữ liệu |
| Trợ năng | Dùng được với cỡ chữ lớn nhất và VoiceOver | Kiểm tra tự động và thử trên iPhone |
| Mã nguồn | Toàn bộ kiểm thử tự động đạt trước khi bàn giao | Chạy kiểm thử ứng dụng và máy chủ |

Ca thử và kết quả nằm trong `TEST-REPORT.md`.

## 4. Cách theo dõi

- Danh sách này được lập ở tuần 4, tổng hợp từ các lỗi và thay đổi đã ghi trong quá trình làm. Từ nay đến ngày thi, xem lại sau mỗi việc trong [PLAN.md](PLAN.md).
- Rủi ro đã xảy ra được ghi vào mục 2 kèm commit xử lý.
- Lỗi làm mất dữ liệu hoặc làm app bị tắt được sửa trước mọi việc khác.
