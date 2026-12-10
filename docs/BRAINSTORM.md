# Hình thành ý tưởng — EasyPhoneK

Bắt đầu dự án: 08/11/2026 · Cập nhật hồ sơ: 03/12/2026

## 1. Ý tưởng đến từ đâu

- **Siri tiếng Việt chưa đáp ứng tốt.** Khi tự dùng, Siri hay hiểu sai hoặc thiếu chức năng mình cần.
- **Muốn làm một ứng dụng AI thật.**  Đưa AI vào một ứng dụng thật.

**Bài toán:** làm sao để người dùng nói hoặc gõ một câu tiếng Việt bình thường, và iPhone chuẩn bị sẵn việc cần làm
(đặt lịch, nhắc việc, gọi điện, nhắn tin, chỉ đường) mà người dùng vẫn kiểm soát được?

**Ý tưởng:** ứng dụng hiểu câu nói, soạn một **bản nháp sửa được**, và mặc định chỉ thực hiện sau khi người dùng xác nhận.

## 2. Người dùng và giả định

| Nhóm | Nhu cầu dự kiến |
|---|---|
| Người dùng iPhone nói tiếng Việt | Làm nhanh việc hằng ngày bằng một câu nói |
| Người lớn tuổi, người ít rành công nghệ | Chữ to, ít bước, được hướng dẫn, khó bấm nhầm |

**Giới hạn:** **chưa khảo sát hay phỏng vấn ai** trước khi làm. Nhu cầu ở bảng trên là giả định từ trải nghiệm cá nhân,
cần kiểm chứng bằng cách cho người thật dùng thử.

## 3. So sánh và chọn hướng

Bảng dưới so sánh các cách giải cho cùng bài toán.

| Hướng | Ưu điểm | Nhược điểm | Kết luận |
|---|---|---|---|
| A. Tạo sẵn phím tắt cho Siri | Nhanh, không cần máy chủ | Vẫn phụ thuộc vào Siri; khó xử lý câu nói tự do | Không chọn |
| B. Chatbot trên web | Dễ làm, chạy trên nhiều thiết bị | Không truy cập được Lịch, Lời nhắc, Danh bạ của iPhone như ứng dụng gốc | Không chọn |
| C. AI tự điều khiển các ứng dụng khác | Tiện nhất nếu làm được | iOS không cho phép; AI hiểu sai có thể gây hậu quả | Không khả thi |
| **D. Ứng dụng iPhone: AI soạn nháp, người dùng xác nhận** | Dùng được chức năng của iPhone; người dùng kiểm tra trước khi làm | Phải làm cả ứng dụng và máy chủ; một số việc chỉ mở sẵn được ứng dụng khác | **Chọn** |

**Lý do chọn đề tài và hướng D:**
1. **Giải quyết nhu cầu thật:** có người cần một trợ lý như vậy.
2. **Chi phí gần bằng 0:** dùng iPhone có sẵn, tài khoản Apple miễn phí, máy chủ và cơ sở dữ liệu gói miễn phí;
   chi phí AI có giới hạn mỗi tháng.

## 4. Công cụ hỗ trợ

Dùng Claude Code để trao đổi ý tưởng, lập trình và soạn tài liệu này. Ý tưởng ban đầu và lý do chọn đề tài
là của dev.
