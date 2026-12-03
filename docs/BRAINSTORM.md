# Hình thành ý tưởng — EasyPhoneK

> Môn CSE3045, dự án cá nhân. Viết ngày **03/12/2026**.
> Mục 1–2 ghi lại lý do ban đầu của em. Mục 3 là phần so sánh **viết sau khi đã làm dự án**.
> Mục 4 tổng hợp từ ghi chép quyết định trong lúc làm và lịch sử Git.

## 1. Ý tưởng đến từ đâu

- **Siri tiếng Việt chưa đáp ứng tốt.** Khi tự dùng, em thấy Siri hay hiểu sai hoặc thiếu chức năng mình cần.
- **Muốn làm một ứng dụng AI thật.** Em muốn học cách đưa AI vào một ứng dụng thật.

**Bài toán:** làm sao để người dùng nói hoặc gõ một câu tiếng Việt bình thường, và iPhone chuẩn bị sẵn việc cần làm
(đặt lịch, nhắc việc, gọi điện, nhắn tin, chỉ đường) mà người dùng vẫn kiểm soát được?

**Ý tưởng:** ứng dụng hiểu câu nói, soạn một **bản nháp sửa được**, và mặc định chỉ thực hiện sau khi người dùng xác nhận.

## 2. Người dùng và giả định

| Nhóm | Nhu cầu dự kiến |
|---|---|
| Người dùng iPhone nói tiếng Việt | Làm nhanh việc hằng ngày bằng một câu nói |
| Người lớn tuổi, người ít rành công nghệ | Chữ to, ít bước, được hướng dẫn, khó bấm nhầm |

**Giới hạn:** em **chưa khảo sát hay phỏng vấn ai** trước khi làm. Nhu cầu ở bảng trên là giả định từ trải nghiệm cá nhân,
cần kiểm chứng bằng cách cho người thật dùng thử.

## 3. So sánh và chọn hướng

Em không cân nhắc đề tài nào khác. Bảng dưới so sánh các **cách giải** cho cùng bài toán.

| Hướng | Ưu điểm | Nhược điểm | Kết luận |
|---|---|---|---|
| A. Tạo sẵn phím tắt cho Siri | Nhanh, không cần máy chủ | Vẫn phụ thuộc vào Siri; khó xử lý câu nói tự do | Không chọn |
| B. Chatbot trên web | Dễ làm, chạy trên nhiều thiết bị | Không truy cập được Lịch, Lời nhắc, Danh bạ của iPhone như ứng dụng gốc | Không chọn |
| C. AI tự điều khiển các ứng dụng khác | Tiện nhất nếu làm được | iOS không cho phép; AI hiểu sai có thể gây hậu quả | Không khả thi |
| **D. Ứng dụng iPhone: AI soạn nháp, người dùng xác nhận** | Dùng được chức năng của iPhone; người dùng kiểm tra trước khi làm | Phải làm cả ứng dụng và máy chủ; một số việc chỉ mở sẵn được ứng dụng khác | **Chọn** |

**Lý do chọn đề tài và hướng D:**
1. **Giải quyết nhu cầu thật:** em tin là có người cần một trợ lý như vậy, dù chưa khảo sát (mục 2).
2. **Chi phí gần bằng 0:** dùng iPhone có sẵn, tài khoản Apple miễn phí, máy chủ và cơ sở dữ liệu gói miễn phí;
   chi phí AI giới hạn 5 USD.

## 4. Ý tưởng nảy ra trong lúc làm

| Ngày | Ý tưởng | Quyết định | Bằng chứng |
|---|---|---|---|
| 08/11 | Chụp giấy hẹn để tạo lịch | Làm, tạm dừng ngày 17/11, mở lại bản đơn giản ngày 27/11 | `2a9bb52`, `6bb660a` |
| 08/11 | Chuẩn bị đặt xe, đặt đồ ăn | Chuyển sang hướng phát triển | Chưa làm |
| 10/11 | Nói chuyện rảnh tay | Làm ngày 18/11 | `1adabdb` |
| 10/11 | Đọc nhãn thuốc, nhãn sản phẩm | Để lại sau | Chưa làm |
| 08/11 | Tóm tắt Gmail, soạn thư nháp | Đưa vào phạm vi chính ngày 17/11 | `680aa4e` |
| 10/11 | Hiểu câu đơn giản ngay trên máy, không gọi AI | Làm từ ngày 18/11, để nhanh hơn và đỡ tốn chi phí | `897896f`, `ce948d9` |
| 20/11 | Hỏi trợ lý khi đang ở ứng dụng khác | Làm | `44a1bbf` |
| 22/11 | Âm lịch và ngày giỗ | Làm, để khác biệt với Siri | `62fe3d9` |
| 22/11 | Hướng dẫn dùng điện thoại từng bước, cảnh báo lừa đảo | Làm, để khác biệt với Siri | `ffe9f30` |
| 22/11 | AI đọc trực tiếp ảnh giấy tờ | Bỏ ngày 27/11 vì nói bằng giọng nhanh hơn | Chưa làm |

Cột "Bằng chứng" là mã commit trong repo, xem bằng `git show <mã>`.

## 5. Công cụ hỗ trợ

Em dùng Claude Code để trao đổi ý tưởng, lập trình và soạn tài liệu này. Ý tưởng ban đầu và lý do chọn đề tài
là của em; bảng so sánh ở mục 3 và phần diễn đạt do AI soạn.
